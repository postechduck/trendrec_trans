# Phase 4: 학습 및 평가

## 개요
- **목표**: Strategy A 구현 및 Douban 실험 완료
- **예상 시간**: 9-12시간
- **의존성**: Phase 3 완료 (전체 모델 통합)
- **완료 조건**: Strategy A 학습 완료 및 평가 결과 확보

---

## Tasks

### Step 4.1: Config 파일 작성
**예상 시간**: 30분

#### Subtasks
- [ ] Config 파일 작성 (`configs/train_config.yaml`)
  ```yaml
  # Model configs
  model:
    hidden_size: 128
    num_layers: 2
    num_heads: 8
    dropout: 0.2

  # Training configs
  training:
    strategy: "stable_freeze"  # default
    batch_size: 128
    device: "cuda"

  # Strategy A: Stable Freeze
  stable_freeze:
    stage1_baseline:
      max_epochs: 100
      lr: 1e-3
      patience: 10
    stage1_popularity:
      max_epochs: 100
      lr: 1e-3
      patience: 10
    stage2_trendness:
      max_epochs: 50
      lr: 5e-4
      patience: 7

  # Data configs
  data:
    dataset: "douban"
    seq_len: 50
    time_window: 7
  ```
- [ ] Config 로드 함수 (`main/utils/config.py`)
- [ ] 테스트

**체크 포인트**:
- [ ] Config 파일 작성 완료
- [ ] 로드 성공

**참고 자료**:
- `plan/07_training_strategy_analysis.md`
- `docs/technical_implementation.md` - Section 7

---

### Step 4.2: Early Stopping 구현
**예상 시간**: 45분

#### Subtasks
- [ ] EarlyStopping 클래스 (`main/utils/early_stopping.py`)
  ```python
  class EarlyStopping:
      def __init__(self, patience=10, min_delta=0.0, mode='min'):
          self.patience = patience
          self.min_delta = min_delta
          self.mode = mode
          self.counter = 0
          self.best_score = None
          self.early_stop = False
          self.best_epoch = 0

      def __call__(self, score, epoch):
          if self.best_score is None:
              self.best_score = score
              self.best_epoch = epoch
              return False

          if self.mode == 'min':
              improved = score < (self.best_score - self.min_delta)
          else:
              improved = score > (self.best_score + self.min_delta)

          if improved:
              self.best_score = score
              self.best_epoch = epoch
              self.counter = 0
          else:
              self.counter += 1
              if self.counter >= self.patience:
                  self.early_stop = True
                  return True

          return False
  ```
- [ ] 테스트

**체크 포인트**:
- [ ] EarlyStopping 클래스 작성 완료
- [ ] 테스트 통과

**참고 자료**:
- `plan/09_early_stopping_update.md`
- `plan/07_training_strategy_analysis.md` - Section 9

---

### Step 4.3: PyTorch Dataset 및 DataLoader
**예상 시간**: 2-3시간

#### Subtasks
- [ ] Dataset 클래스 (`main/data/dataset.py`)
  ```python
  class DoubanDataset(Dataset):
      def __init__(self, data_path, mode='train'):
          self.data = self.load_data(data_path, mode)
          self.item_pop = self.load_popularity_timeseries()
          self.item_emb = self.load_item_embeddings()

      def __len__(self):
          return len(self.data)

      def __getitem__(self, idx):
          sample = self.data[idx]
          return {
              'user_seq': torch.tensor(sample['user_seq']),
              'user_seq_emb': self.item_emb[sample['user_seq']],
              'user_seq_pop': self.get_popularity_at_time(...),
              'target_item': sample['target_item'],
              'label': sample['label'],
              # ...
          }
  ```
- [ ] Collate function (가변 길이 시퀀스 처리)
  ```python
  def collate_fn(batch):
      user_seqs = [item['user_seq'] for item in batch]
      user_seqs_padded = pad_sequence(user_seqs, batch_first=True)
      # ...
      return batched_data
  ```
- [ ] DataLoader 생성
- [ ] 테스트

**체크 포인트**:
- [ ] Dataset 작성 완료
- [ ] DataLoader로 배치 생성 성공
- [ ] Shape 확인

**참고 자료**:
- `docs/technical_implementation.md` - Section 5

---

### Step 4.4: Strategy A - Stage 1-1 (Baseline 학습)
**예상 시간**: 2-3시간

#### Subtasks
- [ ] Baseline 학습 함수 (`main/train/strategy_a.py`)
  ```python
  class StrategyA_StableFreeze:
      def __init__(self, model, config):
          self.model = model
          self.config = config

      def stage1_train_baseline(self, train_loader, val_loader):
          print("[Stage 1-1] Training Baseline Model...")

          optimizer = torch.optim.Adam(
              self.model.baseline.parameters(),
              lr=self.config.baseline_lr
          )
          criterion = nn.BCEWithLogitsLoss()
          early_stopping = EarlyStopping(patience=10, mode='min')

          for epoch in range(self.config.max_epochs_baseline):
              # Training
              train_loss = self._train_epoch_baseline(
                  train_loader, optimizer, criterion
              )

              # Validation
              val_loss = self._validate_epoch_baseline(
                  val_loader, criterion
              )

              # Early stopping
              if early_stopping(val_loss, epoch):
                  print(f"Early stopped at epoch {epoch}")
                  break

              if epoch % 5 == 0:
                  print(f"Epoch {epoch}: Train Loss={train_loss:.4f}, Val Loss={val_loss:.4f}")

          return early_stopping.best_epoch
  ```
- [ ] Training epoch 함수
- [ ] Validation epoch 함수
- [ ] Loss 계산 및 backward
- [ ] 체크포인트 저장
- [ ] 테스트 (작은 데이터)

**체크 포인트**:
- [ ] Baseline 학습 성공
- [ ] Early stopping 작동 확인
- [ ] Loss 감소 확인
- [ ] 체크포인트 저장 성공

**참고 자료**:
- `docs/technical_implementation.md` - Section 4.2 Strategy A
- `plan/07_training_strategy_analysis.md`

---

### Step 4.5: Strategy A - Stage 1-2 (Popularity 학습)
**예상 시간**: 2-3시간

#### Subtasks
- [ ] DeepAR + EMA 학습 함수
  ```python
  def stage1_train_popularity(self, train_loader, val_loader):
      print("[Stage 1-2] Training Popularity Models (DeepAR + EMA)...")

      optimizer = torch.optim.Adam(
          list(self.model.deepar.parameters()) +
          list(self.model.ema.parameters()),
          lr=self.config.popularity_lr
      )
      criterion = nn.MSELoss()
      early_stopping = EarlyStopping(patience=10, mode='min')

      for epoch in range(self.config.max_epochs_popularity):
          train_loss = 0
          for batch in train_loader:
              # EMA prediction
              ema_pred = self.model.ema(batch['popularity_history'])

              # DeepAR prediction
              delta_p = self.model.deepar.predict_change(...)

              # Combined prediction
              p_pred = ema_pred + delta_p

              # Loss
              loss = criterion(p_pred, batch['next_popularity'])

              optimizer.zero_grad()
              loss.backward()
              optimizer.step()
              train_loss += loss.item()

          # Validation
          val_loss = self._validate_epoch_popularity(val_loader)

          # Early stopping
          if early_stopping(val_loss, epoch):
              print(f"Early stopped at epoch {epoch}")
              break

          if epoch % 5 == 0:
              print(f"Epoch {epoch}: Val Loss={val_loss:.4f}")
  ```
- [ ] Validation 함수
- [ ] 인기도 예측 정확도 측정 (MAE, Correlation)
- [ ] 체크포인트 저장

**체크 포인트**:
- [ ] DeepAR + EMA 학습 성공
- [ ] 인기도 예측 정확도 합리적
- [ ] Loss 감소 확인

---

### Step 4.6: Strategy A - Stage 2 (Trendness 학습)
**예상 시간**: 2-3시간

#### Subtasks
- [ ] Trendness 학습 함수 (Freeze 적용)
  ```python
  def stage2_train_trendness(self, train_loader, val_loader):
      print("[Stage 2] Training Trendness Model (Freeze)...")

      # Freeze baseline, deepar, ema
      for param in self.model.baseline.parameters():
          param.requires_grad = False
      for param in self.model.deepar.parameters():
          param.requires_grad = False
      for param in self.model.ema.parameters():
          param.requires_grad = False

      optimizer = torch.optim.Adam(
          self.model.trendness.parameters(),
          lr=self.config.trendness_lr
      )
      criterion = nn.BCEWithLogitsLoss()
      early_stopping = EarlyStopping(patience=7, mode='min')

      for epoch in range(self.config.max_epochs_trendness):
          train_loss = 0
          for batch in train_loader:
              # Forward (frozen models)
              outputs = self.model(batch)

              # Final prediction loss
              loss = criterion(outputs['prediction'], batch['label'])

              optimizer.zero_grad()
              loss.backward()
              optimizer.step()
              train_loss += loss.item()

          # Validation
          val_loss = self._validate_epoch(val_loader)

          # Early stopping
          if early_stopping(val_loss, epoch):
              print(f"Early stopped at epoch {epoch}")
              break

          if epoch % 5 == 0:
              print(f"Epoch {epoch}: Val Loss={val_loss:.4f}")
  ```
- [ ] α 분포 분석
- [ ] 체크포인트 저장

**체크 포인트**:
- [ ] Trendness 학습 성공
- [ ] Freeze 작동 확인
- [ ] α 값 분포 합리적 (0과 1 사이에 분산)

---

### Step 4.7: 평가 메트릭 구현
**예상 시간**: 1.5-2시간

#### Subtasks
- [ ] Recommendation metrics (`main/evaluation/metrics.py`)
  ```python
  def hit_rate_at_k(predictions, targets, k=10):
      _, top_k = torch.topk(predictions, k, dim=1)
      hits = (top_k == targets.unsqueeze(1)).any(dim=1)
      return hits.float().mean().item()

  def ndcg_at_k(predictions, targets, k=10):
      # NDCG calculation
      pass

  def mrr(predictions, targets):
      # MRR calculation
      pass
  ```
- [ ] Popularity prediction metrics
  ```python
  def popularity_mae(pred_pop, true_pop):
      return torch.abs(pred_pop - true_pop).mean().item()

  def popularity_correlation(pred_pop, true_pop):
      # Pearson, Spearman correlation
      pass
  ```
- [ ] Evaluator 클래스 (`main/evaluation/evaluator.py`)
- [ ] 테스트

**체크 포인트**:
- [ ] 모든 메트릭 구현 완료
- [ ] 테스트 통과

**참고 자료**:
- `docs/technical_implementation.md` - Section 6

---

### Step 4.8: 전체 학습 파이프라인
**예상 시간**: 1시간

#### Subtasks
- [ ] Main training script (`main/train/train.py`)
  ```python
  def main():
      # Config load
      config = load_config('configs/train_config.yaml')

      # Data load
      train_loader = create_dataloader('train', config)
      val_loader = create_dataloader('valid', config)
      test_loader = create_dataloader('test', config)

      # Model
      model = IntegratedRecommender(config).to(config.device)

      # Strategy
      trainer = StrategyA_StableFreeze(model, config)

      # Train
      model = trainer.train(train_loader, val_loader)

      # Evaluate
      results = evaluate(model, test_loader)
      print(results)

      # Save
      save_checkpoint(model, 'checkpoints/strategy_a_final.pth')
      save_results(results, 'results/strategy_a_results.json')
  ```
- [ ] Logger 설정 (TensorBoard or WandB)
- [ ] 실행 스크립트 (`scripts/train.sh`)

**체크 포인트**:
- [ ] 전체 파이프라인 실행 성공
- [ ] 로그 정상 출력

---

### Step 4.9: Douban 실험 실행
**예상 시간**: 실행 시간 (대기)

#### Subtasks
- [ ] Strategy A로 Douban 학습 실행
  ```bash
  python main/train/train.py --strategy stable_freeze
  ```
- [ ] 학습 모니터링
  - Loss 추이
  - Early stopping 시점
  - α 분포 변화
- [ ] 체크포인트 저장 확인
- [ ] 로그 수집

**체크 포인트**:
- [ ] 학습 완료
- [ ] 체크포인트 저장 확인
- [ ] 로그 저장 확인

---

### Step 4.10: 평가 및 결과 분석
**예상 시간**: 1-2시간

#### Subtasks
- [ ] Test 데이터 평가
  ```python
  def evaluate(model, test_loader):
      model.eval()
      all_predictions = []
      all_targets = []

      with torch.no_grad():
          for batch in test_loader:
              outputs = model(batch)
              all_predictions.append(outputs['prediction'])
              all_targets.append(batch['label'])

      # Calculate metrics
      hr_10 = hit_rate_at_k(all_predictions, all_targets, k=10)
      ndcg_10 = ndcg_at_k(all_predictions, all_targets, k=10)
      # ...

      return {'HR@10': hr_10, 'NDCG@10': ndcg_10, ...}
  ```
- [ ] 결과 저장 (`results/douban/strategy_a_results.json`)
- [ ] 결과 분석
  - Hit Rate@K
  - NDCG@K
  - 인기도 예측 MAE
  - α 분포 분석
- [ ] 시각화 (`notebooks/result_analysis.ipynb`)
  - 메트릭 비교
  - α 분포 히스토그램
  - Case study

**체크 포인트**:
- [ ] 평가 완료
- [ ] 결과 저장 완료
- [ ] 분석 노트북 작성

---

### Step 4.11: Ablation Study
**예상 시간**: 2-3시간

#### Subtasks
- [ ] Baseline only 평가
- [ ] Popularity only 평가
- [ ] Fixed β (Grid search) 평가
- [ ] Learned α (Strategy A) 평가
- [ ] 비교 분석

**체크 포인트**:
- [ ] Ablation study 완료
- [ ] 결과 비교 표 작성

**참고 자료**:
- `plan/07_training_strategy_analysis.md` - Ablation Study

---

### Step 4.12: PARE 비교 실험 (필수)
**예상 시간**: 2-3시간

**⚠️ 중요**: PARE와의 공정한 비교를 통한 개선점 검증

#### Subtasks
- [ ] **PARE 비교 스크립트 작성** (`experiments/compare_with_pare.py`)
  ```python
  def run_pare_comparison():
      """PARE와의 성능 비교 실험"""

      # 1. PARE 스타일 실험 (Fixed β)
      results_pare_style = {}
      for beta in [0.0, 0.1, 0.2, 0.3, 0.4, 0.5, 0.6, 0.7, 0.8, 0.9, 1.0]:
          # Fixed β로 결합
          y_pred = (1 - beta) * y_baseline + beta * p_popularity
          results_pare_style[beta] = evaluate(y_pred, y_true)
          print(f"β={beta}: HR@10={results_pare_style[beta]['hr@10']:.4f}")

      # Best β 찾기
      best_beta = max(results_pare_style,
                      key=lambda b: results_pare_style[b]['hr@10'])

      # 2. 우리 모델 (Learned α)
      results_ours = evaluate_learned_alpha(model, test_loader)

      # 3. 비교 분석
      compare_results(results_pare_style, results_ours, best_beta)
  ```

- [ ] **PAREComparison 클래스 작성** (`main/evaluation/pare_comparison.py`)
  ```python
  class PAREComparison:
      """PARE와의 비교 분석 도구"""

      def __init__(self, model, test_loader):
          self.model = model
          self.test_loader = test_loader

      def grid_search_beta(self, beta_range=None):
          """Grid search for best β (PARE 방식)"""
          if beta_range is None:
              beta_range = [i * 0.1 for i in range(11)]  # 0.0~1.0

          results = {}
          for beta in beta_range:
              results[beta] = self._evaluate_fixed_beta(beta)

          return results

      def _evaluate_fixed_beta(self, beta):
          """Fixed β로 평가"""
          all_predictions = []
          all_targets = []

          for batch in self.test_loader:
              # Baseline score
              y_baseline = self.model.baseline(batch['user_seq'])

              # Popularity score
              p_pop = self.model.ema(batch['pop_history']) + \
                      self.model.deepar.predict_change(batch)

              # Fixed β fusion
              y_pred = (1 - beta) * y_baseline + beta * p_pop

              all_predictions.append(y_pred)
              all_targets.append(batch['target'])

          # Calculate metrics
          return calculate_metrics(all_predictions, all_targets)

      def evaluate_learned_alpha(self):
          """Learned α로 평가 (우리 방식)"""
          all_predictions = []
          all_targets = []
          all_alphas = []

          for batch in self.test_loader:
              outputs = self.model(batch)
              all_predictions.append(outputs['prediction'])
              all_targets.append(batch['target'])
              all_alphas.append(outputs['alpha'])

          results = calculate_metrics(all_predictions, all_targets)
          results['alpha_distribution'] = self._analyze_alpha(all_alphas)
          return results

      def _analyze_alpha(self, alphas):
          """α 분포 분석"""
          alphas = torch.cat(alphas).cpu().numpy()
          return {
              'mean': float(np.mean(alphas)),
              'std': float(np.std(alphas)),
              'min': float(np.min(alphas)),
              'max': float(np.max(alphas)),
              'median': float(np.median(alphas))
          }

      def generate_comparison_report(self, pare_results, our_results, best_beta):
          """비교 리포트 생성"""
          report = {
              'pare_best_beta': best_beta,
              'pare_best_performance': pare_results[best_beta],
              'our_performance': our_results,
              'improvement': {
                  metric: our_results[metric] - pare_results[best_beta][metric]
                  for metric in ['hr@10', 'ndcg@10', 'mrr']
              },
              'alpha_vs_beta': {
                  'fixed_beta': best_beta,
                  'learned_alpha_mean': our_results['alpha_distribution']['mean']
              }
          }
          return report
  ```

- [ ] **비교 결과 테이블 생성**
  ```python
  def create_comparison_table(results):
      """비교 결과 마크다운 테이블 생성"""
      table = """
      # PARE Comparison Results

      ## Performance Comparison
      | Method | HR@5 | HR@10 | NDCG@10 | MRR |
      |--------|------|-------|---------|-----|
      | Baseline only (β=0) | {bl_hr5:.4f} | {bl_hr10:.4f} | {bl_ndcg:.4f} | {bl_mrr:.4f} |
      | Popularity only (β=1) | {pop_hr5:.4f} | {pop_hr10:.4f} | {pop_ndcg:.4f} | {pop_mrr:.4f} |
      | PARE (β=0.5) | {pare_05_hr5:.4f} | {pare_05_hr10:.4f} | {pare_05_ndcg:.4f} | {pare_05_mrr:.4f} |
      | PARE (best β={best_beta}) | {pare_best_hr5:.4f} | {pare_best_hr10:.4f} | {pare_best_ndcg:.4f} | {pare_best_mrr:.4f} |
      | **Ours (Learned α)** | **{ours_hr5:.4f}** | **{ours_hr10:.4f}** | **{ours_ndcg:.4f}** | **{ours_mrr:.4f}** |

      ## Improvement over PARE
      - HR@10: {improve_hr10:+.2%}
      - NDCG@10: {improve_ndcg:+.2%}
      - MRR: {improve_mrr:+.2%}

      ## α vs β Analysis
      - PARE Best β (Fixed): {best_beta}
      - Our α (Learned, Mean): {alpha_mean:.4f} ± {alpha_std:.4f}
      - Our α Range: [{alpha_min:.4f}, {alpha_max:.4f}]

      ## Key Findings
      - Learned α allows personalized fusion weights
      - α distribution shows user preference diversity
      - Fixed β cannot capture individual differences
      """
      return table.format(**results)
  ```

- [ ] **실험 실행**
  ```bash
  python experiments/compare_with_pare.py --dataset douban --checkpoint checkpoints/strategy_a_final.pth
  ```

- [ ] **결과 저장** (`results/douban/pare_comparison.json`)
- [ ] **시각화 노트북** (`notebooks/pare_comparison_analysis.ipynb`)
  - β별 성능 그래프
  - α 분포 히스토그램
  - PARE vs Ours 비교 차트

**체크 포인트**:
- [ ] PAREComparison 클래스 작성 완료
- [ ] Grid search (β) 실행 완료
- [ ] Learned α 평가 완료
- [ ] 비교 리포트 생성 완료
- [ ] 결과 저장 및 시각화 완료

**비교 메트릭**:
- [ ] Recommendation: HR@5, HR@10, NDCG@10, MRR
- [ ] Popularity Prediction: MAE, RMSE, Correlation
- [ ] α vs β: 분포 분석, 개인화 효과

**참고 자료**:
- `claude.md` - PARE 비교 실험 설정
- `PARE-main/PARE-main/code/integrate.py`

---

## 완료 조건 체크리스트

### 필수 조건
- [ ] 모든 Step 4.1 ~ 4.10 완료
- [ ] Strategy A 학습 완료
- [ ] Test 데이터 평가 완료
- [ ] 결과 저장 및 분석 완료

### 파일 생성
- [ ] `configs/train_config.yaml`
- [ ] `main/train/strategy_a.py`
- [ ] `main/train/train.py`
- [ ] `main/evaluation/metrics.py`
- [ ] `main/evaluation/evaluator.py`
- [ ] `main/utils/early_stopping.py`
- [ ] `checkpoints/strategy_a_final.pth`
- [ ] `results/douban/strategy_a_results.json`

### 문서화
- [ ] 실험 결과 문서 (`results/douban/experiment_report.md`)
- [ ] 분석 노트북 작성

### Git
- [ ] 각 Step 완료 시 commit
- [ ] 최종 commit: `[Phase4] Complete Strategy A training and evaluation - {시간}`

### 로그
- [ ] worklog 작성
- [ ] nextwork 작성 (Phase 5 또는 Strategy B 준비)

---

## 다음 Phase 준비

### 선택 1: Phase 5 (Amazon Dataset)
- Amazon 데이터 다운로드
- 전처리 파이프라인 적용

### 선택 2: Strategy B 구현
- Strategy A 결과 분석 후 결정
- Fine-tuning 구현

---

## Troubleshooting

### 학습이 불안정
- Learning rate 감소
- Gradient clipping 적용
- Batch size 조정

### Early stopping이 너무 빠름
- Patience 증가
- Validation set 크기 확인

### 메모리 부족
- Batch size 감소
- Gradient accumulation
- Mixed precision training

### α가 극단적
- MLP 구조 조정
- Learning rate 조정
- Regularization 추가

---

**Phase 4 시작일**: {작성 시 입력}
**Phase 4 완료일**: {완료 시 입력}
**실제 소요 시간**: {완료 시 입력}
