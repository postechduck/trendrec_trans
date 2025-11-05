# 구현 단계별 계획

> **참고**: 기술적 구현 세부사항은 [../docs/technical_implementation.md](../docs/technical_implementation.md)를 참고하세요.

---

## Phase 1: 환경 설정 및 데이터 전처리

### Step 1.1: 개발 환경 구축
- [ ] Python 가상환경 생성
- [ ] 필요 라이브러리 설치
  - PyTorch
  - Transformers
  - NumPy, Pandas
  - scikit-learn
  - matplotlib, seaborn (시각화)
- [ ] GPU 환경 설정 확인

**예상 시간**: 30분

**생성할 파일**:
- `requirements.txt`
- `environment.yml` (conda 사용 시)

---

### Step 1.2: Douban Dataset 전처리
- [ ] 데이터 로딩 및 탐색
  - `moviereviews_cleaned.txt` 분석
  - `movies_cleaned.txt` 분석
  - `users_cleaned.txt` 분석
- [ ] 시계열 데이터 구축
  - Timestamp 기준 정렬
  - Train/Validation/Test 분할 (시간 순서 유지)
- [ ] 인기도(Popularity) 계산
  - 시간 윈도우별 interaction 횟수 집계
  - 정규화 (Min-Max or Z-score)
- [ ] 아이템 메타데이터 전처리
  - Title, Category 등 텍스트 정보 추출
  - LLM 임베딩 생성 (사전 학습 모델 사용)

**예상 시간**: 2-3시간

**생성할 파일**:
- `src/data/data_loader.py`
- `src/data/preprocessor.py`
- `src/data/popularity_calculator.py`

---

## Phase 2: 기본 모듈 구현

### Step 2.1: EMA Module 구현
- [ ] EMA 클래스 작성
- [ ] 단위 테스트 작성
- [ ] 시각화 (인기도 원본 vs EMA)

**예상 시간**: 1시간

**생성할 파일**:
- `src/models/ema.py`
- `tests/test_ema.py`

**구현 가이드**: [docs/technical_implementation.md#2-ema-구현](../docs/technical_implementation.md)

---

### Step 2.2: DeepAR Module 구현
- [ ] DeepAR Cell 구조 설계
  - RNN/LSTM/GRU 기반 선택
  - 4가지 입력 처리 레이어
- [ ] Seasonal Embedding Layer (월 임베딩)
- [ ] LLM Embedding 통합
- [ ] 인기도 예측 출력 레이어
- [ ] 손실 함수 정의

**예상 시간**: 4-5시간

**생성할 파일**:
- `src/models/deepar.py`
- `src/models/embeddings.py`
- `tests/test_deepar.py`

**구현 가이드**: [docs/technical_implementation.md#1-deepar-구현-세부사항](../docs/technical_implementation.md)

---

### Step 2.3: Baseline Model 선택 및 적용
- [ ] 기존 모델 선정 (추천: SASRec)
- [ ] PARE 코드베이스에서 baseline 참조
- [ ] Douban 데이터셋에 맞게 조정
- [ ] 학습 및 검증
- [ ] 추천 점수 출력 인터페이스 구축

**예상 시간**: 3-4시간

**생성할 파일**:
- `src/models/baseline.py`
- `src/models/sasrec.py` (선택 시)

**참고 논문**: [docs/references.md#3-sasrec](../docs/references.md)

---

## Phase 3: 핵심 모듈 구현

### Step 3.1: Trendness Model 구현
- [ ] Transformer Encoder 구조
  - Multi-head Self-attention
  - Positional Encoding
  - Layer Normalization
- [ ] 입력 준비
  - Item embedding + Popularity score concatenation
  - Sequence 형태로 변환
- [ ] MLP Layer (α 예측)
  - Last hidden state 활용
  - Output: sigmoid(α) ∈ [0, 1]
- [ ] 손실 함수 설계

**예상 시간**: 5-6시간

**생성할 파일**:
- `src/models/trendness_model.py`
- `src/models/transformer_encoder.py`

**구현 가이드**: [docs/technical_implementation.md#3-trendness-model-구현](../docs/technical_implementation.md)

---

### Step 3.2: Integration Module 구현
- [ ] 최종 예측 수식 구현
  ```python
  y_new = (1 - alpha) * y_baseline + alpha * p_popularity
  ```
- [ ] 전체 Forward Pass 통합
  1. DeepAR → p_trend
  2. EMA → p_status
  3. p_popularity = p_trend + p_status
  4. Baseline → y_baseline
  5. Trendness Model → alpha
  6. Final fusion
- [ ] End-to-end 학습 파이프라인

**예상 시간**: 3-4시간

**생성할 파일**:
- `src/models/integrated_model.py`
- `src/train/trainer.py`

**구현 가이드**: [docs/technical_implementation.md#4-통합-모델-및-학습](../docs/technical_implementation.md)

---

## Phase 4: 학습 및 평가

### Step 4.1: 학습 파이프라인 구축

> **중요**: 3가지 학습 전략 구현 (자세한 내용: [plan/07_training_strategy_analysis.md](07_training_strategy_analysis.md))

- [ ] 학습 설정
  - Optimizer (Adam)
  - Learning Rate Scheduler
  - Batch Size 설정
- [ ] **Strategy A: Stable Freeze (기본, 필수)** ⭐
  - Stage 1-1: Baseline 독립 학습 (10 epochs)
  - Stage 1-2: DeepAR + EMA 독립 학습 (10 epochs)
  - Stage 2: Trendness Model 학습 (Freeze, 10 epochs)
  - **총 20 epochs**
- [ ] **Strategy B: Progressive Fine-tuning (선택적)**
  - Stage 1-2: Strategy A와 동일
  - Stage 3: End-to-end Fine-tuning (5 epochs)
  - **총 25 epochs**
- [ ] **Strategy C: Full End-to-End (선택적, 고급)**
  - 전체 모델 동시 학습 (50 epochs)
  - **비추천** (불안정)
- [ ] 전략 선택 인터페이스
  - `--strategy` argument 구현
  - config.yaml에서 전략 설정
- [ ] 체크포인트 저장
- [ ] 로깅 (TensorBoard or WandB)

**예상 시간**: 4-5시간

**생성할 파일**:
- `src/train/train.py` (전략 선택 포함)
- `src/train/strategy_a.py` (Stable Freeze)
- `src/train/strategy_b.py` (Progressive Fine-tuning)
- `src/train/strategy_c.py` (Full End-to-End)
- `src/utils/logger.py`
- `configs/train_config.yaml` (3가지 전략 설정)

**구현 우선순위**:
1. **Strategy A 구현 및 테스트** (필수) ⭐⭐⭐⭐⭐
2. Strategy B 구현 (선택적) ⭐⭐⭐⭐
3. Strategy C 구현 (선택적) ⭐⭐

---

### Step 4.2: 평가 메트릭 구현
- [ ] Recommendation Metrics
  - Hit Rate@K
  - NDCG@K
  - MRR (Mean Reciprocal Rank)
- [ ] Popularity Prediction Metrics
  - MAE, RMSE
  - Correlation (Pearson, Spearman)
- [ ] 평가 스크립트 작성

**예상 시간**: 2-3시간

**생성할 파일**:
- `src/evaluation/metrics.py`
- `src/evaluation/evaluator.py`

**구현 가이드**: [docs/technical_implementation.md#6-평가-메트릭-구현](../docs/technical_implementation.md)

---

### Step 4.3: 실험 및 결과 분석

> **실험 순서**: Strategy A → Ablation Study → (선택) Strategy B → (선택) Strategy C

- [ ] **1단계: Strategy A로 Baseline 확보** ⭐ (필수)
  - Baseline 단독 성능 측정
  - Strategy A (Stable Freeze) 학습 및 평가
  - 결과 기록 및 분석
- [ ] **2단계: Ablation Study** ⭐ (필수)
  - Baseline only
  - Popularity only (PARE 스타일)
  - Fixed β (Grid search 0~1)
  - Learned α (Strategy A)
  - 각 모듈 기여도 분석
- [ ] **3단계: Strategy B 실험** (선택적)
  - Strategy B (Progressive Fine-tuning) 학습
  - Strategy A와 비교
  - 성능 향상 여부 확인
- [ ] **4단계: Strategy C 실험** (선택적, 비추천)
  - Strategy C (Full End-to-End) 학습
  - 다른 전략들과 비교
  - 불안정성 분석
- [ ] 결과 시각화
  - 전략별 성능 비교 그래프
  - 인기도 예측 정확도 시각화
  - α 값 분포 분석
  - Case Study

**예상 시간**: 5-7시간

**생성할 파일**:
- `experiments/strategy_a_experiment.py` (필수)
- `experiments/ablation_study.py` (필수)
- `experiments/strategy_b_experiment.py` (선택)
- `experiments/strategy_c_experiment.py` (선택)
- `notebooks/result_analysis.ipynb`
- `results/strategy_comparison.csv`

---

## Phase 5: Amazon Dataset 확장

### Step 5.1: Amazon Dataset 전처리
- [ ] 데이터셋 다운로드
- [ ] Douban과 동일한 전처리 파이프라인 적용
- [ ] 도메인 특성 분석

**예상 시간**: 2-3시간

**생성할 파일**:
- `src/data/amazon_loader.py`

---

### Step 5.2: Amazon Dataset 실험
- [ ] 학습 및 평가
- [ ] Douban 결과와 비교
- [ ] 도메인 간 전이 학습 (선택)

**예상 시간**: 3-4시간

**생성할 파일**:
- `experiments/amazon_experiment.py`

---

## Phase 6: 최적화 및 문서화

### Step 6.1: 코드 최적화
- [ ] 성능 프로파일링
- [ ] 병목 구간 개선
- [ ] Multi-GPU 학습 지원 (선택)
- [ ] 추론 속도 최적화

**예상 시간**: 2-3시간

---

### Step 6.2: 문서화
- [ ] README.md 작성
  - 프로젝트 소개
  - 설치 방법
  - 실행 방법
  - 결과 요약
- [ ] 코드 주석 정리
- [ ] API 문서 생성 (Sphinx 등)
- [ ] 실험 결과 리포트

**예상 시간**: 2-3시간

**생성할 파일**:
- `README.md`
- `docs/api_reference.md`
- `docs/experiment_results.md`

---

## 총 예상 소요 시간

| Phase | 내용 | 예상 시간 |
|-------|------|-----------|
| Phase 1 | 환경 설정 및 데이터 전처리 | 3-4시간 |
| Phase 2 | 기본 모듈 구현 | 8-10시간 |
| Phase 3 | 핵심 모듈 구현 | 8-10시간 |
| Phase 4 | 학습 및 평가 | 9-12시간 |
| Phase 5 | Amazon Dataset 확장 | 5-7시간 |
| Phase 6 | 최적화 및 문서화 | 4-6시간 |
| **총합** | | **37-49시간** |

> **참고**: 위 시간은 순수 작업 시간 기준입니다.
> 모델 학습 대기 시간은 포함되지 않았습니다.

---

## 🎯 마일스톤

### Milestone 1: 핵심 프로토타입 (1주)
- ✅ Phase 1 완료
- ✅ Phase 2 완료
- ✅ Phase 3.1 완료 (Trendness Model)
- ✅ 간단한 통합 테스트

### Milestone 2: Douban 실험 완료 (2-3주)
- ✅ Phase 3.2 완료 (Integration)
- ✅ Phase 4 완료 (학습 및 평가)
- ✅ Douban Dataset 실험 결과 확보

### Milestone 3: 확장 및 마무리 (4주)
- ✅ Phase 5 완료 (Amazon Dataset)
- ✅ Phase 6 완료 (최적화 및 문서화)
- ✅ 논문/발표 자료 준비

---

## 📚 관련 문서

- **기술 구현 가이드**: [../docs/technical_implementation.md](../docs/technical_implementation.md)
- **프로젝트 구조**: [../docs/project_structure.md](../docs/project_structure.md)
- **참고 논문**: [../docs/references.md](../docs/references.md)
