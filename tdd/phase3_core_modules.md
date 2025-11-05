# Phase 3: 핵심 모듈 구현

## 개요
- **목표**: Trendness Model 및 Integration Module 구현
- **예상 시간**: 8-10시간
- **의존성**: Phase 2 완료 (기본 모듈 준비)
- **완료 조건**: 전체 모델 통합 및 End-to-end 테스트 성공

---

## Tasks

### Step 3.1: Transformer Encoder 구현
**예상 시간**: 2-3시간

#### Subtasks
- [ ] Transformer Encoder 클래스 (`main/models/transformer_encoder.py`)
  ```python
  class TransformerEncoder(nn.Module):
      def __init__(self, config):
          self.layers = nn.ModuleList([
              TransformerEncoderLayer(
                  d_model=config.hidden_size,
                  nhead=config.num_heads,
                  dim_feedforward=config.ffn_dim,
                  dropout=config.dropout
              )
              for _ in range(config.num_layers)
          ])
          self.norm = nn.LayerNorm(config.hidden_size)
  ```
- [ ] Multi-head Self-attention
- [ ] Feed-forward network
- [ ] Layer normalization
- [ ] Residual connection
- [ ] 테스트

**체크 포인트**:
- [ ] Transformer Encoder 구현 완료
- [ ] Forward pass 성공
- [ ] 출력 shape 확인

**참고 자료**:
- PyTorch Transformer 튜토리얼
- `docs/technical_implementation.md` - Section 3
- `framework/framework_fig3.png`

---

### Step 3.2: Positional Encoding 구현
**예상 시간**: 1시간

#### Subtasks
- [ ] Positional Encoding 클래스 (`main/models/embeddings.py`)
  ```python
  class PositionalEncoding(nn.Module):
      def __init__(self, d_model, max_len=5000):
          super().__init__()
          pe = torch.zeros(max_len, d_model)
          position = torch.arange(0, max_len).unsqueeze(1)
          div_term = torch.exp(
              torch.arange(0, d_model, 2) * -(math.log(10000.0) / d_model)
          )
          pe[:, 0::2] = torch.sin(position * div_term)
          pe[:, 1::2] = torch.cos(position * div_term)
          self.register_buffer('pe', pe)

      def forward(self, x):
          # x: [batch, seq_len, d_model]
          return x + self.pe[:x.size(1), :]
  ```
- [ ] Sinusoidal encoding 구현
- [ ] 테스트

**체크 포인트**:
- [ ] Positional encoding 추가 확인
- [ ] Shape 일치 확인

**참고 자료**:
- "Attention is All You Need" 논문
- `docs/technical_implementation.md` - Section 3.2

---

### Step 3.3: Trendness Model 구현 - 입력 준비
**예상 시간**: 1.5-2시간

#### Subtasks
- [ ] 입력 준비 함수 작성 (`main/data/dataset.py`)
  ```python
  def prepare_trendness_input(user_interactions, item_embeddings, popularity_history):
      """
      각 interaction마다 [item_emb, popularity_at_that_time] concat

      Returns:
          Tensor [seq_len, emb_dim + 1]
      """
      sequence = []
      for item_id, timestamp in user_interactions:
          item_emb = item_embeddings[item_id]  # [emb_dim]
          pop_at_time = popularity_history[item_id][timestamp]  # scalar

          # Concat
          combined = torch.cat([
              item_emb,
              torch.tensor([pop_at_time])
          ], dim=0)
          sequence.append(combined)

      return torch.stack(sequence)  # [seq_len, emb_dim + 1]
  ```
- [ ] User interaction history 추출
- [ ] 해당 시점 인기도 추출
- [ ] Concat 구현
- [ ] Batch collation 함수

**체크 포인트**:
- [ ] 입력 형태 확인: [batch, seq_len, emb_dim + 1]
- [ ] 인기도 값이 올바르게 매핑되는지 확인

**참고 자료**:
- `plan/02_architecture_details.md` - Trendness Model 입력
- `docs/technical_implementation.md` - Section 3.1

---

### Step 3.4: Trendness Model 구현 - 메인 모델
**예상 시간**: 2-3시간

#### Subtasks
- [ ] Trendness Model 클래스 (`main/models/trendness_model.py`)
  ```python
  class TrendnessModel(nn.Module):
      def __init__(self, config):
          # Input projection: (item_emb + popularity) → hidden_size
          self.input_proj = nn.Linear(
              config.item_emb_dim + 1,
              config.hidden_size
          )

          # Positional Encoding
          self.pos_encoder = PositionalEncoding(config.hidden_size)

          # Transformer Encoder
          encoder_layer = nn.TransformerEncoderLayer(...)
          self.transformer = nn.TransformerEncoder(encoder_layer, num_layers)

          # α 예측 MLP
          self.alpha_predictor = nn.Sequential(
              nn.Linear(config.hidden_size, config.hidden_size // 2),
              nn.ReLU(),
              nn.Dropout(config.dropout),
              nn.Linear(config.hidden_size // 2, 1),
              nn.Sigmoid()  # α ∈ [0, 1]
          )

      def forward(self, user_sequence):
          # user_sequence: [batch, seq_len, item_emb_dim + 1]
          x = self.input_proj(user_sequence)
          x = self.pos_encoder(x)

          # Transformer (permute for PyTorch)
          x = x.permute(1, 0, 2)  # [seq_len, batch, hidden]
          x = self.transformer(x)
          x = x.permute(1, 0, 2)  # [batch, seq_len, hidden]

          # Use last hidden state
          last_hidden = x[:, -1, :]  # [batch, hidden]

          # Predict α
          alpha = self.alpha_predictor(last_hidden)  # [batch, 1]
          return alpha
  ```
- [ ] Input projection layer
- [ ] Transformer encoder 통합
- [ ] MLP for α prediction
- [ ] Sigmoid activation
- [ ] 테스트 (`tests/test_trendness_model.py`)

**체크 포인트**:
- [ ] Forward pass 성공
- [ ] 출력 α ∈ [0, 1] 확인
- [ ] Shape: [batch, 1]

**참고 자료**:
- `docs/technical_implementation.md` - Section 3
- `framework/framework_fig3.png`

---

### Step 3.5: Integration Module 구현
**예상 시간**: 2-3시간

#### Subtasks
- [ ] 통합 모델 클래스 (`main/models/integrated_model.py`)
  ```python
  class IntegratedRecommender(nn.Module):
      def __init__(self, config):
          super().__init__()
          self.deepar = DeepAR(config)
          self.ema = EMA(learnable=True)
          self.trendness = TrendnessModel(config)
          self.baseline = SASRec(config)

      def forward(self, batch):
          # 1. Baseline prediction
          y_baseline = self.baseline(batch['user_seq'])

          # 2. Popularity prediction
          ema_pred = self.ema(batch['item_pop_history'])
          delta_p = self.deepar.predict_change(...)
          p_popularity = ema_pred + delta_p

          # 3. Trendness Model: α
          user_seq_with_pop = torch.cat([
              batch['user_seq_emb'],
              batch['user_seq_pop']
          ], dim=-1)
          alpha = self.trendness(user_seq_with_pop)

          # 4. Final fusion
          target_baseline = y_baseline.gather(1, batch['target_item'].unsqueeze(1))
          y_new = (1 - alpha) * target_baseline + alpha * p_popularity.unsqueeze(1)

          return {
              'prediction': y_new,
              'alpha': alpha,
              'popularity': p_popularity,
              'ema_pred': ema_pred,
              'delta_p': delta_p,
              'baseline': target_baseline
          }
  ```
- [ ] 전체 Forward pass 통합
- [ ] 최종 예측 수식 구현
  ```
  y_new = (1 - α) * y_baseline + α * p_popularity
  ```
- [ ] 출력 딕셔너리 구성
- [ ] 테스트 (`tests/test_integration.py`)

**체크 포인트**:
- [ ] 전체 모델 forward pass 성공
- [ ] 각 모듈 출력 확인
- [ ] 최종 예측 shape 확인

**참고 자료**:
- `docs/technical_implementation.md` - Section 4.1
- `plan/02_architecture_details.md` - Final Fusion

---

### Step 3.6: End-to-End 테스트
**예상 시간**: 1시간

#### Subtasks
- [ ] Dummy 데이터로 전체 모델 테스트
  ```python
  def test_integrated_model_forward():
      config = Config()
      model = IntegratedRecommender(config)

      batch = {
          'user_seq': torch.randint(0, 1000, (32, 50)),
          'user_seq_emb': torch.randn(32, 50, 768),
          'user_seq_pop': torch.randn(32, 50, 1),
          'item_pop_history': torch.randn(32, 10),
          'target_item': torch.randint(0, 1000, (32,)),
          # ...
      }

      outputs = model(batch)
      assert 'prediction' in outputs
      assert outputs['prediction'].shape == (32, 1)
  ```
- [ ] Shape 검증
- [ ] 메모리 사용량 측정
- [ ] GPU 사용 확인
- [ ] 간단한 학습 테스트 (1-2 batch)

**체크 포인트**:
- [ ] End-to-end forward pass 성공
- [ ] Backward pass (gradient) 성공
- [ ] 메모리 사용량 합리적

---

## 완료 조건 체크리스트

### 필수 조건
- [ ] 모든 Step 3.1 ~ 3.6 완료
- [ ] `main/models/` 파일 작성 완료
  - `transformer_encoder.py`
  - `trendness_model.py`
  - `integrated_model.py`
- [ ] 전체 모델 통합 성공
- [ ] End-to-end 테스트 통과

### 테스트
- [ ] `tests/test_trendness_model.py` 통과
- [ ] `tests/test_integration.py` 통과
- [ ] Dummy 데이터 학습 테스트 성공

### 문서화
- [ ] 코드 주석 작성
- [ ] Docstring 추가
- [ ] 통합 모델 구조 문서

### Git
- [ ] 각 Step 완료 시 commit
- [ ] 최종 commit: `[Phase3] Complete core modules and integration - {시간}`

### 로그
- [ ] worklog 작성
- [ ] nextwork 작성 (Phase 4 준비)

---

## 다음 Phase 준비

### Phase 4 사전 준비
- [ ] 학습 전략 문서 읽기
  - `plan/07_training_strategy_analysis.md`
  - `plan/08_training_strategy_update_summary.md`
  - `plan/09_early_stopping_update.md`
- [ ] Strategy A (Stable Freeze) 이해
- [ ] Early Stopping 구현 준비

### 확인 사항
- [ ] 전체 모델이 정상 작동
- [ ] 실제 데이터로 테스트 준비
- [ ] Config 파일 작성 준비

---

## Troubleshooting

### Transformer 학습 불안정
- Learning rate 감소
- Warmup 적용
- Layer normalization 확인
- Gradient clipping

### α 값이 극단적 (0 또는 1)
- MLP 구조 조정
- Dropout 추가
- 학습률 조정

### 메모리 부족
- Batch size 줄이기
- Sequence length 제한
- Gradient accumulation

---

**Phase 3 시작일**: {작성 시 입력}
**Phase 3 완료일**: {완료 시 입력}
**실제 소요 시간**: {완료 시 입력}
