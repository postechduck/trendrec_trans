# 아키텍처 세부 설계

## 전체 시스템 구조

```
┌─────────────────────────────────────────────────────────────────┐
│                       전체 프레임워크                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  [인기도 History] ──┬─→ [ EMA Module ]                          │
│                     │    (평균치 예측)                           │
│                     │           │                               │
│                     │           ↓                               │
│                     │    ┌─────────────┐                        │
│                     └─→ │   DeepAR    │                        │
│                     +    │   Module    │─┬──→ [Popularity]      │
│                [Season,  │ (변화량 예측)│ │    Prediction       │
│                 LLM emb] └─────────────┘ │     p^(T,i)          │
│                                           │                      │
│                                           ↓                      │
│  [User Interaction] ──→ [ Baseline  ] ───┬─→ ┌─────────────┐   │
│      History              Model           │   │   Final     │   │
│                        (개인화 추천)       │   │   Fusion    │──→ 최종
│                           y_u^i            └─→ │ (가중 결합) │   예측
│                                                └─────────────┘   │
│                                                      ↑            │
│  [User Interaction                                   │            │
│   + Popularity] ──────→ [ Trendness Model ] ────────┘            │
│                            (α 학습)                               │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 모듈별 상세 설계

### 1. DeepAR Module (인기도 **변화량** 예측)

**모델 출처**: ✨ **기존 모델 활용**
- Amazon의 DeepAR (2019) - 시계열 예측 모델
- 논문: "DeepAR: Probabilistic Forecasting with Autoregressive Recurrent Networks"
- 구현체: **GluonTS 라이브러리** 또는 PyTorch 재구현

**목적**: 시계열 패턴을 학습하여 미래 인기도 **변화량**을 예측

**입력 (Covariates 4가지)**:
1. **Index**: 시퀀스 내 시점이 아이템 출시일로부터 지난 시간
2. **Seasonal Embedding**: 시점의 월 (1월~12월) 임베딩
3. **LLM Embedding**: 아이템 메타데이터 (title, category, brand 등)
4. **인기도 History**: T 시점 아이템 i의 과거 인기도 시계열

**구조** (DeepAR 원본):
```
DeepAR Cell (LSTM/GRU 기반)
├── Input: [index, season_emb, llm_emb, popularity_history]
├── Hidden State: 이전 시점 정보 전달 (Autoregressive)
├── Covariates: 4가지 입력을 DeepAR의 covariates로 전달
└── Output: 다음 시점의 인기도 변화량 Δp^(T,i)
```

**출력**:
- `Δp^(T,i)`: T 시점 아이템 i의 인기도 **변화량** (양수/음수 가능)

**학습**:
- 손실 함수: MSE(predicted_change, actual_change)
- actual_change = popularity[t] - popularity[t-1]

**구현 참고**:
- GluonTS: `gluonts.model.deepar.DeepAREstimator`
- 또는 PyTorch로 직접 구현
- Covariates 통합 방법은 [docs/references.md](../docs/references.md#2-deepar) 참고

---

### 2. EMA Module (인기도 **평균치** 예측)

**목적**: 과거 인기도의 지수 이동 평균으로 **평균치**를 예측

**입력**:
- 인기도 History: [p(t-n), ..., p(t-1), p(t)]

**수식**:
```
EMA(t) = α * EMA(t-1) + (1-α) * popularity(t)
```

**출력**:
- `EMA_pred`: 다음 시점의 예상 평균 인기도

**파라미터**:
- α: 평활 계수 (0 < α < 1, 학습 가능)

---

### 3. Popularity Fusion (인기도 결합)

**목적**: EMA 평균치 + DeepAR 변화량 → 최종 인기도 예측

**수식**:
```
p^(T,i) = EMA_pred + Δp^(T,i)
```

**의미**:
- EMA_pred: 안정적인 평균 수준 (베이스라인)
- Δp^(T,i): 트렌드 변화 (상승/하락)
- 합: 최종 예측 인기도

**학습**:
- DeepAR과 EMA 각각 독립적으로 학습
- 최종 목표: p^(T,i)가 실제 인기도에 근접

---

### 4. Baseline Model (개인화 추천)

**목적**: 기존 협업 필터링/딥러닝 기반 추천 모델

**입력**:
- User의 interaction history

**출력**:
- `y_u^i`: 사용자 u가 아이템 i를 선택할 점수

**구현 옵션**:
- SASRec (Self-Attention Sequential Recommendation)
- BERT4Rec
- GRU4Rec
- 기타 sequential recommendation 모델

---

### 5. Trendness Model (가중치 α 학습)

**목적**: 사용자가 인기도를 얼마나 중요하게 여기는지 학습

**입력** (⭐ 중요):
- **User interaction sequence**: 사용자의 과거 interaction 시퀀스
- **각 시점의 데이터**: `concat(item_embedding, popularity_at_that_time)`
- **최종 입력 형태**: `[seq_len, emb_dim + 1]`

**입력 예시**:
```
사용자의 interaction history:
시점 t1: 영화A 시청 → [영화A_emb(768차원), 당시인기도_A(1차원)] → concat → [769차원]
시점 t2: 영화B 시청 → [영화B_emb(768차원), 당시인기도_B(1차원)] → concat → [769차원]
시점 t3: 영화C 시청 → [영화C_emb(768차원), 당시인기도_C(1차원)] → concat → [769차원]
...

최종 입력: [seq_len, 769]
```

**구조**:
```
┌────────────────────────────────┐
│  Input Layer                   │
│  각 interaction:               │
│  concat([item_emb, popularity])│
│  → [seq_len, emb_dim + 1]      │
└────────────────────────────────┘
            ↓
┌────────────────────────────────┐
│  Transformer Encoder           │
│  - Self-attention over         │
│    interaction sequence        │
│  - Positional Encoding         │
│  - 시간 순서 고려               │
└────────────────────────────────┘
            ↓
┌────────────────────────────────┐
│  MLP Layer                     │
│  - Input: last hidden state    │
│  - Output: α (user preference  │
│    for popular items)          │
│  - Activation: Sigmoid         │
└────────────────────────────────┘
```

**출력**:
- `α`: 사용자의 인기도 선호 가중치 (0~1)
  - α=0: 완전히 개인화 추천만
  - α=1: 완전히 인기도 기반만
  - 0<α<1: 둘의 균형

**학습 메커니즘**:
- 모델이 "사용자가 과거에 인기 있는 아이템을 얼마나 선택했는지" 패턴 학습
- 인기 아이템 위주로 interaction → α 높게 예측
- 마이너 아이템 위주로 interaction → α 낮게 예측

---

### 6. Final Fusion (최종 예측)

**최종 결합 수식**:
```
y_new(u, i, T) = (1 - α) * y_u^i + α * p^(T,i)

여기서:
- y_u^i: Baseline 모델의 개인화 점수
- p^(T,i) = EMA_pred + Δp^(T,i): 예측 인기도
- α: Trendness Model이 예측한 가중치
```

**의미**:
- 사용자마다 다른 α 값
- 인기에 민감한 사용자 → α 높음
- 개인 취향이 강한 사용자 → α 낮음

---

## 데이터 플로우

```
Raw Data
   │
   ├─→ User Interaction History ──────────────→ Baseline Model ──→ y_u^i
   │                                                                   │
   │                                                                   ↓
   ├─→ Item Popularity History ───┬─→ EMA ────→ EMA_pred ──┐      ┌──────┐
   │                               │                         ├─→ + │      │
   │                               └─→ DeepAR ──→ Δp ───────┘      │Final │
   │                                    (변화량)                    │Fusion│→ y_new
   │                                                                │      │
   └─→ User Interaction + Popularity ──→ Trendness Model ──→ α ──→└──────┘
                                            (가중치 학습)
```

**단계별 설명**:
1. **인기도 예측 경로**:
   - EMA: 평균치 예측 (안정적)
   - DeepAR: 변화량 예측 (트렌드)
   - 합산: p^(T,i) = EMA_pred + Δp

2. **개인화 경로**:
   - Baseline Model: 사용자-아이템 선호도

3. **가중치 학습**:
   - Trendness Model: 사용자의 인기도 민감도 α

4. **최종 융합**:
   - (1-α) * 개인화 + α * 인기도
