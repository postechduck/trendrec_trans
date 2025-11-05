# Phase 2: 기본 모듈 구현

## 개요
- **목표**: EMA, DeepAR, Baseline 모델 구현 완료
- **예상 시간**: 8-10시간
- **의존성**: Phase 1 완료 (전처리 데이터 준비)
- **완료 조건**: 각 모듈 독립 실행 및 테스트 통과

---

## Tasks

### Step 2.1: EMA Module 구현
**예상 시간**: 1-1.5시간

#### Subtasks
- [ ] EMA 클래스 작성 (`main/models/ema.py`)
  ```python
  class EMA(nn.Module):
      def __init__(self, alpha=0.9, learnable=True):
          # alpha: 평활 계수
          # learnable: alpha를 학습 가능하게 할지
          pass

      def forward(self, popularity_history):
          # Input: [batch, seq_len]
          # Output: [batch] - 다음 시점 예측
          pass
  ```
- [ ] EMA 계산 로직 구현
  ```python
  ema = alpha * ema_prev + (1 - alpha) * popularity[t]
  ```
- [ ] Learnable alpha 구현
  - `nn.Parameter` 사용
  - Sigmoid로 0~1 범위 제한
- [ ] 단위 테스트 작성 (`tests/test_ema.py`)
  ```python
  def test_ema_forward():
      model = EMA(alpha=0.9)
      input = torch.randn(32, 10)  # batch=32, seq_len=10
      output = model(input)
      assert output.shape == (32,)
  ```
- [ ] 시각화 (인기도 원본 vs EMA)

**체크 포인트**:
- [ ] EMA 클래스 작성 완료
- [ ] Forward pass 성공
- [ ] 단위 테스트 통과
- [ ] Alpha 값 학습 가능 확인

**참고 자료**:
- `docs/technical_implementation.md` - Section 2
- `plan/02_architecture_details.md` - EMA Module

---

### Step 2.2: DeepAR Module - 기본 구조
**예상 시간**: 2-3시간

#### Subtasks
- [ ] DeepAR Cell 구조 설계 (`main/models/deepar.py`)
  ```python
  class DeepARCell(nn.Module):
      def __init__(self, config):
          self.index_emb = nn.Linear(1, hidden_size)
          self.season_emb = nn.Embedding(12, hidden_size)
          self.llm_proj = nn.Linear(llm_dim, hidden_size)
          self.pop_proj = nn.Linear(1, hidden_size)
          self.rnn = nn.GRU(...)
          self.output_layer = nn.Linear(hidden_size, 1)
  ```
- [ ] RNN/LSTM/GRU 선택 (GRU 추천)
- [ ] 4가지 입력 처리 레이어
  - Index embedding
  - Seasonal embedding
  - LLM projection
  - Popularity projection
- [ ] Hidden state 관리
- [ ] 변화량 예측 출력 레이어

**체크 포인트**:
- [ ] DeepAR 클래스 정의 완료
- [ ] 4가지 입력 레이어 구현
- [ ] Forward pass 정의

**참고 자료**:
- `docs/technical_implementation.md` - Section 1
- DeepAR 논문
- `framework/framework_fig2.png`

---

### Step 2.3: DeepAR Module - Forward & 학습
**예상 시간**: 2-3시간

#### Subtasks
- [ ] Forward pass 구현
  ```python
  def forward(self, index, season, llm_emb, popularity, hidden=None):
      # Embed all inputs
      idx_emb = self.index_emb(index.unsqueeze(-1))
      seas_emb = self.season_emb(season)
      llm_proj = self.llm_proj(llm_emb)
      pop_proj = self.pop_proj(popularity.unsqueeze(-1))

      # Concatenate
      combined = torch.cat([idx_emb, seas_emb, llm_proj, pop_proj], dim=-1)

      # RNN forward
      output, hidden = self.rnn(combined, hidden)

      # Predict change (Δp)
      delta_p = self.output_layer(output)
      return delta_p, hidden
  ```
- [ ] 변화량 계산 (Ground truth)
  ```python
  actual_change = popularity[:, 1:] - popularity[:, :-1]
  ```
- [ ] 손실 함수 정의 (MSE)
- [ ] 학습 루프 작성 (간단 버전)
- [ ] 단위 테스트 (`tests/test_deepar.py`)

**체크 포인트**:
- [ ] Forward pass 성공
- [ ] 변화량 예측 출력 확인
- [ ] Loss 계산 성공
- [ ] 작은 데이터로 학습 테스트

**참고 자료**:
- `docs/technical_implementation.md` - Section 1.1, 1.2

---

### Step 2.4: Seasonal Embedding Layer
**예상 시간**: 30분

#### Subtasks
- [ ] Seasonal embedding 클래스 (`main/models/embeddings.py`)
  ```python
  class SeasonalEmbedding(nn.Module):
      def __init__(self, embedding_dim):
          self.embedding = nn.Embedding(12, embedding_dim)

      def forward(self, timestamps):
          # Extract month from timestamp
          months = self.extract_month(timestamps)
          return self.embedding(months)

      def extract_month(self, timestamps):
          # Convert timestamp to month (1-12)
          pass
  ```
- [ ] Timestamp → Month 변환 함수
- [ ] 테스트

**체크 포인트**:
- [ ] Month 추출 성공
- [ ] Embedding 생성 확인

---

### Step 2.5: Baseline Model - 확장 가능한 구조 구현
**예상 시간**: 3-4시간

**⚠️ 중요**: 확장 가능한 설계로 구현하여 다양한 Baseline 모델 지원

#### Subtasks
- [ ] **Abstract Base Class 작성** (`main/models/baseline.py`)
  ```python
  class BaselineModel(nn.Module):
      """
      Base class for all baseline recommender models

      ⚠️ 확장성: 새로운 Baseline 모델은 이 클래스를 상속
      """
      def __init__(self, config):
          super().__init__()
          self.num_items = config.num_items
          self.config = config

      def forward(self, user_seq):
          """
          Args:
              user_seq: [batch, seq_len] - user interaction sequence
          Returns:
              scores: [batch, num_items] - recommendation scores
          """
          raise NotImplementedError("Subclass must implement forward()")

      def get_name(self):
          """Return model name for logging"""
          return self.__class__.__name__
  ```

- [ ] **SASRec 구현** (기본 모델, `main/models/sasrec.py`)
  ```python
  from .baseline import BaselineModel

  class SASRec(BaselineModel):
      """SASRec: Self-Attentive Sequential Recommendation (기본)"""
      def __init__(self, config):
          super().__init__(config)
          self.item_emb = nn.Embedding(config.num_items, config.hidden_size)
          self.pos_emb = nn.Embedding(config.max_len, config.hidden_size)
          self.transformer_blocks = nn.ModuleList([
              TransformerBlock(config) for _ in range(config.num_blocks)
          ])
          self.out = nn.Linear(config.hidden_size, config.num_items)

      def forward(self, item_seq):
          # Self-attention based sequential recommendation
          pass
  ```

- [ ] **Model Factory 작성** (`main/models/model_factory.py`)
  ```python
  def create_baseline_model(model_type: str, config):
      """
      Factory function to create baseline models

      Args:
          model_type: 'sasrec', 'bert4rec', 'gru4rec', 등
          config: Model configuration

      Returns:
          BaselineModel instance

      ⚠️ 확장성: 새 모델 추가 시 여기에 등록
      """
      models = {
          'sasrec': SASRec,
          # 'bert4rec': BERT4Rec,  # 향후 추가 가능
          # 'gru4rec': GRU4Rec,    # 향후 추가 가능
      }

      if model_type not in models:
          raise ValueError(f"Unknown model type: {model_type}")

      return models[model_type](config)
  ```

- [ ] PARE 코드베이스에서 baseline 참조
  - `PARE-main/PARE-main/code/` 확인
- [ ] Douban 데이터에 맞게 조정
- [ ] 학습 및 검증 스크립트
- [ ] 평가 메트릭 (Hit Rate, NDCG)
- [ ] 테스트 (`tests/test_baseline.py`)
  ```python
  def test_baseline_extensibility():
      """확장성 테스트"""
      config = Config()

      # SASRec (기본)
      model1 = create_baseline_model('sasrec', config)
      assert isinstance(model1, BaselineModel)

      # 다른 모델로 쉽게 교체 가능
      # model2 = create_baseline_model('bert4rec', config)
  ```

**체크 포인트**:
- [ ] BaselineModel Abstract Class 작성 완료
- [ ] SASRec 구현 완료 (기본 모델)
- [ ] Model Factory 작성 완료
- [ ] Douban 데이터로 학습 테스트
- [ ] 기본 성능 측정 (Hit Rate@10)
- [ ] 확장성 테스트 통과

**확장 가능성**:
- [ ] 새 모델 추가 시 `BaselineModel` 상속만 하면 됨
- [ ] Config 파일로 모델 선택 가능
  ```yaml
  baseline:
    type: "sasrec"  # 또는 "bert4rec", "gru4rec"
  ```

**참고 자료**:
- `docs/references.md` - SASRec 논문
- SASRec GitHub: https://github.com/kang205/SASRec
- `PARE-main/PARE-main/code/integrate.py`
- `claude.md` - 확장성 설계 원칙

---

### Step 2.6: 통합 테스트 및 디버깅
**예상 시간**: 1시간

#### Subtasks
- [ ] 각 모듈 독립 실행 테스트
  - EMA: 인기도 history → 예측
  - DeepAR: 4가지 입력 → 변화량
  - Baseline: User seq → 추천 점수
- [ ] 입출력 shape 확인
- [ ] 간단한 통합 스크립트 작성
  ```python
  # Quick integration test
  ema = EMA()
  deepar = DeepAR(config)
  baseline = SASRec(config)

  # Test with dummy data
  pop_history = torch.randn(32, 10)
  ema_pred = ema(pop_history)
  print(f"EMA output shape: {ema_pred.shape}")
  # ...
  ```
- [ ] 디버깅

**체크 포인트**:
- [ ] 모든 모듈 독립 실행 성공
- [ ] Shape 일치 확인
- [ ] 메모리 사용량 확인

---

## 완료 조건 체크리스트

### 필수 조건
- [ ] 모든 Step 2.1 ~ 2.6 완료
- [ ] `main/models/` 파일 작성 완료
  - `ema.py`
  - `deepar.py`
  - `embeddings.py`
  - `baseline.py` (또는 `sasrec.py`)
- [ ] 각 모듈 단위 테스트 통과
- [ ] 간단한 학습 테스트 성공

### 테스트
- [ ] `tests/test_ema.py` 통과
- [ ] `tests/test_deepar.py` 통과
- [ ] `tests/test_baseline.py` 통과

### 문서화
- [ ] 코드 주석 작성
- [ ] Docstring 추가
- [ ] 모델 구조 문서 작성 (선택)

### Git
- [ ] 각 Step 완료 시 commit
- [ ] 최종 commit: `[Phase2] Complete basic modules - {시간}`

### 로그
- [ ] worklog 작성
- [ ] nextwork 작성 (Phase 3 준비)

---

## 다음 Phase 준비

### Phase 3 사전 준비
- [ ] Transformer 구조 복습
- [ ] Positional Encoding 이해
- [ ] Attention 메커니즘 복습

### 확인 사항
- [ ] Phase 2 모듈들이 모두 정상 작동
- [ ] 데이터 로드 속도 acceptable
- [ ] GPU 메모리 사용량 체크

---

## Troubleshooting

### Shape mismatch
- 각 레이어의 입출력 shape 확인
- Print로 중간 shape 출력
- Assertion 추가

### Gradient 폭발/소실
- Gradient clipping 적용
- Learning rate 조정
- Layer normalization 추가

### 학습이 안됨
- 작은 데이터로 sanity check
- Loss가 감소하는지 확인
- Overfitting 테스트 (동일 배치 반복)

---

**Phase 2 시작일**: {작성 시 입력}
**Phase 2 완료일**: {완료 시 입력}
**실제 소요 시간**: {완료 시 입력}
