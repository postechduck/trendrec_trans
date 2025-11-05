# 기술적 고려사항 및 구현 팁

## 1. DeepAR 구현 세부사항

**⭐ 중요**: DeepAR은 **기존에 존재하는 모델**입니다!
- Amazon이 개발한 시계열 예측 모델 (2019)
- **GluonTS 라이브러리**를 통해 사용 가능
- 또는 PyTorch로 재구현 가능

**핵심**: 우리 프로젝트에서는 인기도의 **변화량(Δp)**을 예측하도록 활용

### 1.1 입력 처리

**4가지 입력 통합**:
```python
class DeepARCell(nn.Module):
    def __init__(self, config):
        self.index_emb = nn.Linear(1, config.hidden_size)
        self.season_emb = nn.Embedding(12, config.hidden_size)  # 1~12월
        self.llm_proj = nn.Linear(config.llm_dim, config.hidden_size)
        self.pop_proj = nn.Linear(1, config.hidden_size)

        self.rnn = nn.GRU(
            input_size=config.hidden_size * 4,
            hidden_size=config.hidden_size,
            num_layers=config.num_layers
        )

        # 변화량 예측 레이어
        self.output_layer = nn.Linear(config.hidden_size, 1)

    def forward(self, index, season, llm_emb, popularity, hidden=None):
        # Shape: [batch, seq_len, hidden_size]
        idx_emb = self.index_emb(index.unsqueeze(-1))
        seas_emb = self.season_emb(season)
        llm_proj = self.llm_proj(llm_emb)
        pop_proj = self.pop_proj(popularity.unsqueeze(-1))

        # Concatenate all inputs
        combined = torch.cat([idx_emb, seas_emb, llm_proj, pop_proj], dim=-1)

        # RNN forward
        output, hidden = self.rnn(combined, hidden)

        # Predict popularity CHANGE (Δp)
        delta_p = self.output_layer(output)  # 변화량 (양수/음수)
        return delta_p, hidden
```

### 1.2 학습: 변화량 예측

**손실 함수**: 변화량에 대한 MSE
```python
def train_deepar(model, data_loader, optimizer):
    criterion = nn.MSELoss()

    for batch in data_loader:
        popularity_history = batch['popularity_history']  # [batch, seq_len]

        # 변화량 계산 (ground truth)
        actual_change = popularity_history[:, 1:] - popularity_history[:, :-1]

        # DeepAR로 변화량 예측
        delta_p, _ = model(
            index=batch['index'],
            season=batch['season'],
            llm_emb=batch['llm_emb'],
            popularity=popularity_history[:, :-1]  # t까지 사용, t+1 예측
        )

        # 변화량 loss
        loss = criterion(delta_p, actual_change)

        optimizer.zero_grad()
        loss.backward()
        optimizer.step()
```

### 1.3 추론: 미래 인기도 변화량 예측

```python
def predict_change(model, item_id, current_time):
    """
    Returns: Δp^(T,i) - 다음 시점의 예측 변화량
    """
    # Hidden state 초기화 (과거 history 활용)
    hidden = None
    for t in range(history_start, current_time):
        _, hidden = model(
            index=t - release_date[item_id],
            season=get_season(t),
            llm_emb=item_embeddings[item_id],
            popularity=popularity_history[item_id][t],
            hidden=hidden
        )

    # T+1 시점의 변화량 예측
    delta_p, _ = model(
        index=current_time + 1 - release_date[item_id],
        season=get_season(current_time + 1),
        llm_emb=item_embeddings[item_id],
        popularity=popularity_history[item_id][current_time],
        hidden=hidden
    )

    return delta_p  # 변화량
```

---

## 2. EMA 구현

**핵심**: EMA는 인기도의 **평균치**를 예측합니다.

### 2.1 지수 이동 평균 계산

```python
class EMA(nn.Module):
    def __init__(self, alpha=0.9, learnable=True):
        """
        alpha: 평활 계수 (0 < alpha < 1)
               - 높을수록 과거에 더 많은 가중치
               - 낮을수록 최근에 더 많은 가중치
        learnable: alpha를 학습 가능한 파라미터로 만들지 여부
        """
        super().__init__()
        if learnable:
            # 학습 가능한 alpha (sigmoid로 0~1 범위)
            self.alpha_logit = nn.Parameter(torch.tensor(2.0))  # sigmoid(2) ≈ 0.88
        else:
            self.register_buffer('alpha', torch.tensor(alpha))

    def get_alpha(self):
        if hasattr(self, 'alpha_logit'):
            return torch.sigmoid(self.alpha_logit)
        return self.alpha

    def forward(self, popularity_history):
        """
        popularity_history: [batch, seq_len] - 시간별 인기도
        returns: EMA 예측값 (다음 시점의 평균치)
        """
        alpha = self.get_alpha()
        ema_values = []
        ema = popularity_history[:, 0]  # 초기값

        for t in range(popularity_history.size(1)):
            ema = alpha * ema + (1 - alpha) * popularity_history[:, t]
            ema_values.append(ema)

        # 마지막 EMA 값이 다음 시점의 예측
        return ema_values[-1]  # [batch]
```

### 2.2 학습: 평균치 예측

**손실 함수**: 예측 평균치와 실제 인기도의 MSE
```python
def train_ema(model, data_loader, optimizer):
    criterion = nn.MSELoss()

    for batch in data_loader:
        popularity_history = batch['popularity_history']  # [batch, seq_len]
        next_popularity = batch['next_popularity']  # [batch] - 다음 시점의 실제 인기도

        # EMA로 평균치 예측
        ema_pred = model(popularity_history)

        # 평균치 loss
        loss = criterion(ema_pred, next_popularity)

        optimizer.zero_grad()
        loss.backward()
        optimizer.step()
```

---

## 3. Trendness Model 구현

**⭐ 입력 중요**: item embedding과 popularity를 **concat**해서 입력!

### 3.1 입력 준비

```python
def prepare_trendness_input(user_interactions, item_embeddings, popularity_history):
    """
    각 interaction마다 [item_emb, popularity_at_that_time]을 concat

    Args:
        user_interactions: List[(item_id, timestamp)] - 유저 interaction 시퀀스
        item_embeddings: dict - {item_id: embedding}
        popularity_history: dict - {item_id: {timestamp: popularity}}

    Returns:
        Tensor [seq_len, emb_dim + 1] - concat된 입력
    """
    sequence = []

    for item_id, timestamp in user_interactions:
        # 아이템 임베딩 (예: 768차원)
        item_emb = item_embeddings[item_id]  # [emb_dim]

        # 그 당시의 인기도 (1차원)
        pop_at_time = popularity_history[item_id][timestamp]  # scalar

        # Concat: [emb_dim + 1] → 예: [769]
        combined = torch.cat([
            item_emb,
            torch.tensor([pop_at_time])
        ], dim=0)

        sequence.append(combined)

    return torch.stack(sequence)  # [seq_len, emb_dim + 1]
```

### 3.2 Transformer Encoder

```python
class TrendnessModel(nn.Module):
    def __init__(self, config):
        super().__init__()

        # Input projection: (item_emb + popularity) → hidden_size
        # 예: 769차원 (768 + 1) → 256차원
        self.input_proj = nn.Linear(
            config.item_emb_dim + 1,  # item_emb + popularity_score
            config.hidden_size
        )

        # Positional Encoding
        self.pos_encoder = PositionalEncoding(config.hidden_size)

        # Transformer Encoder
        encoder_layer = nn.TransformerEncoderLayer(
            d_model=config.hidden_size,
            nhead=config.num_heads,
            dim_feedforward=config.ffn_dim,
            dropout=config.dropout
        )
        self.transformer = nn.TransformerEncoder(
            encoder_layer,
            num_layers=config.num_layers
        )

        # α 예측 MLP
        self.alpha_predictor = nn.Sequential(
            nn.Linear(config.hidden_size, config.hidden_size // 2),
            nn.ReLU(),
            nn.Dropout(config.dropout),
            nn.Linear(config.hidden_size // 2, 1),
            nn.Sigmoid()  # α ∈ [0, 1]
        )

    def forward(self, user_sequence):
        """
        user_sequence: [batch, seq_len, item_emb_dim + 1]
                       (item embedding + popularity at interaction time)
        """
        # Project input
        x = self.input_proj(user_sequence)  # [batch, seq_len, hidden]

        # Add positional encoding
        x = self.pos_encoder(x)

        # Transformer (permute for PyTorch: [seq_len, batch, hidden])
        x = x.permute(1, 0, 2)
        x = self.transformer(x)
        x = x.permute(1, 0, 2)

        # Use last hidden state
        last_hidden = x[:, -1, :]  # [batch, hidden]

        # Predict α
        alpha = self.alpha_predictor(last_hidden)  # [batch, 1]

        return alpha
```

### 3.2 Positional Encoding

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
        """
        x: [batch, seq_len, d_model]
        """
        seq_len = x.size(1)
        return x + self.pe[:seq_len, :].unsqueeze(0)
```

---

## 4. 통합 모델 및 학습

### 4.1 Forward Pass

```python
class IntegratedRecommender(nn.Module):
    def __init__(self, config):
        super().__init__()
        self.deepar = DeepAR(config)
        self.ema = EMA(learnable=True)
        self.trendness = TrendnessModel(config)
        self.baseline = SASRec(config)  # or other baseline

    def forward(self, batch):
        """
        batch: {
            'user_seq': [batch, seq_len] - user interaction history
            'item_pop_history': [batch, time_len] - target item popularity history
            'target_item': [batch] - 예측 대상 아이템
            ...
        }
        """
        # 1. Baseline prediction (개인화 추천)
        y_baseline = self.baseline(batch['user_seq'])  # [batch, num_items]

        # 2. Popularity prediction (인기도 예측)
        # 2-1. EMA: 평균치 예측
        ema_pred = self.ema(batch['item_pop_history'])  # [batch]

        # 2-2. DeepAR: 변화량 예측
        delta_p = self.deepar.predict_change(
            batch['target_item'],
            batch['current_time']
        )  # [batch]

        # 2-3. 합산: 최종 인기도 = 평균 + 변화량
        p_popularity = ema_pred + delta_p  # [batch]

        # 3. Trendness Model: 가중치 α 예측
        user_seq_with_pop = torch.cat([
            batch['user_seq_emb'],
            batch['user_seq_pop']
        ], dim=-1)  # [batch, seq_len, emb_dim + 1]

        alpha = self.trendness(user_seq_with_pop)  # [batch, 1]

        # 4. Final fusion: (1-α) * 개인화 + α * 인기도
        # target_item에 해당하는 baseline 점수 추출
        target_baseline = y_baseline.gather(1, batch['target_item'].unsqueeze(1))  # [batch, 1]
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

### 4.2 학습 전략 (3가지 옵션 + Early Stopping)

> **참고**: 자세한 전략 분석은 [../plan/07_training_strategy_analysis.md](../plan/07_training_strategy_analysis.md) 참조
>
> **기본 추천**: Strategy A (Stable Freeze)
> **중요**: 모든 전략에 Early Stopping 적용 (과적합 방지 및 최적 시점 자동 선택)

#### **Strategy A: Stable Freeze (기본, 추천)** ⭐

```python
class StrategyA_StableFreeze:
    """Strategy A: Stage 1-2만 (안정적, PARE 비교 가능)"""

    def __init__(self, model, config):
        self.model = model
        self.config = config

    def train(self, train_loader, val_loader):
        """전체 학습 파이프라인"""
        print("=" * 50)
        print("Strategy A: Stable Freeze Training")
        print("=" * 50)

        # Stage 1: Baseline 학습
        self.stage1_train_baseline(train_loader, epochs=10)

        # Stage 1: Popularity 학습 (DeepAR + EMA)
        self.stage1_train_popularity(train_loader, epochs=10)

        # Stage 2: Trendness 학습 (Freeze)
        self.stage2_train_trendness(train_loader, epochs=10, freeze=True)

        print("✅ Strategy A 완료!")
        return self.model

    def stage1_train_baseline(self, train_loader, val_loader, max_epochs=100, patience=10):
        """Stage 1-1: Baseline 모델 독립 학습 (Early Stopping)"""
        print("\n[Stage 1-1] Training Baseline Model (max epochs={}, patience={})...".format(max_epochs, patience))

        optimizer = torch.optim.Adam(
            self.model.baseline.parameters(),
            lr=1e-3
        )
        criterion = nn.BCEWithLogitsLoss()

        # Early Stopping
        early_stopping = EarlyStopping(patience=patience, mode='min')

        for epoch in range(max_epochs):
            # Training
            train_loss = 0
            for batch in train_loader:
                # Baseline 추천 점수
                y_pred = self.model.baseline(batch['user_seq'])

                # Loss
                loss = criterion(y_pred, batch['label'])

                optimizer.zero_grad()
                loss.backward()
                optimizer.step()
                train_loss += loss.item()

            # Validation
            val_loss = self.validate_baseline(val_loader)

            # Early Stopping
            if early_stopping(val_loss, epoch):
                print(f"  ✅ Early stopped at epoch {epoch} (best: {early_stopping.best_epoch})")
                break

            if epoch % 5 == 0:
                print(f"  Epoch {epoch}/{max_epochs}: Val Loss = {val_loss:.4f}")

    def stage1_train_popularity(self, train_loader, epochs=10):
        """Stage 1-2: DeepAR과 EMA를 인기도 예측 태스크로 학습"""
        print("\n[Stage 1-2] Training Popularity Models (DeepAR + EMA)...")

        # DeepAR과 EMA 파라미터만 학습
        optimizer = torch.optim.Adam(
            list(self.model.deepar.parameters()) +
            list(self.model.ema.parameters()),
            lr=1e-3
        )
        criterion = nn.MSELoss()

        for epoch in range(epochs):
            for batch in train_loader:
                # EMA 평균치 예측
                ema_pred = self.model.ema(batch['popularity_history'])

                # DeepAR 변화량 예측
                delta_p = self.model.deepar.predict_change(
                    batch['target_item'],
                    batch['current_time']
                )

                # 최종 인기도 = EMA + DeepAR
                p_pred = ema_pred + delta_p

                # 실제 인기도와 비교
                loss = criterion(p_pred, batch['next_popularity'])

                optimizer.zero_grad()
                loss.backward()
                optimizer.step()

            if epoch % 2 == 0:
                val_loss = self.validate_popularity(val_loader)
                print(f"  Epoch {epoch}: Val Loss = {val_loss:.4f}")

    def stage2_train_trendness(self, train_loader, epochs=10, freeze=True):
        """Stage 2: Trendness Model로 α 학습 (DeepAR, EMA, Baseline 고정)"""
        print("\n[Stage 2] Training Trendness Model...")

        if freeze:
            print("  - Freezing Baseline, DeepAR, EMA...")
            # Freeze popularity modules
            for param in self.model.baseline.parameters():
                param.requires_grad = False
            for param in self.model.deepar.parameters():
                param.requires_grad = False
            for param in self.model.ema.parameters():
                param.requires_grad = False

        optimizer = torch.optim.Adam(
            self.model.trendness.parameters(),
            lr=5e-4
        )
        criterion = nn.BCEWithLogitsLoss()

        for epoch in range(epochs):
            for batch in train_loader:
                # Forward (frozen 모델들 사용)
                outputs = self.model(batch)

                # Final prediction loss
                loss = criterion(outputs['prediction'], batch['label'])

                optimizer.zero_grad()
                loss.backward()
                optimizer.step()

            if epoch % 2 == 0:
                val_loss = self.validate(val_loader)
                print(f"  Epoch {epoch}: Val Loss = {val_loss:.4f}")
```

---

#### **Strategy B: Progressive Fine-tuning (실험적)**

```python
class StrategyB_ProgressiveFinetune:
    """Strategy B: Stage 1-2-3 (최고 성능 추구)"""

    def __init__(self, model, config):
        self.model = model
        self.config = config
        self.strategy_a = StrategyA_StableFreeze(model, config)

    def train(self, train_loader, val_loader):
        """전체 학습 파이프라인"""
        print("=" * 50)
        print("Strategy B: Progressive Fine-tuning")
        print("=" * 50)

        # Stage 1-2: Strategy A와 동일
        self.strategy_a.stage1_train_baseline(train_loader, epochs=10)
        self.strategy_a.stage1_train_popularity(train_loader, epochs=10)
        self.strategy_a.stage2_train_trendness(train_loader, epochs=10, freeze=True)

        # Stage 3: Fine-tuning (추가)
        self.stage3_finetune(train_loader, val_loader, epochs=5)

        print("✅ Strategy B 완료!")
        return self.model

    def stage3_finetune(self, train_loader, val_loader, epochs=5):
        """Stage 3: End-to-end Fine-tuning"""
        print("\n[Stage 3] End-to-end Fine-tuning...")
        print("  - Unfreezing all modules...")

        # Unfreeze all
        for param in self.model.parameters():
            param.requires_grad = True

        # 작은 learning rate 사용
        optimizer = torch.optim.Adam(
            self.model.parameters(),
            lr=1e-5  # 매우 작은 LR
        )

        criterion_rec = nn.BCEWithLogitsLoss()
        criterion_pop = nn.MSELoss()

        for epoch in range(epochs):
            for batch in train_loader:
                outputs = self.model(batch)

                # Recommendation loss
                rec_loss = criterion_rec(
                    outputs['prediction'],
                    batch['label']
                )

                # Popularity prediction loss (auxiliary)
                pop_loss = criterion_pop(
                    outputs['popularity'],
                    batch['popularity_target']
                )

                # Total loss (weighted)
                loss = rec_loss + 0.1 * pop_loss

                optimizer.zero_grad()
                loss.backward()
                optimizer.step()

            val_loss = self.validate(val_loader)
            print(f"  Epoch {epoch}: Val Loss = {val_loss:.4f}")
```

---

#### **Strategy C: Full End-to-End (고급, 비추천)**

```python
class StrategyC_FullEndToEnd:
    """Strategy C: 전체 동시 학습 (불안정, 고급 사용자용)"""

    def __init__(self, model, config):
        self.model = model
        self.config = config

    def train(self, train_loader, val_loader):
        """전체 모델 동시 학습"""
        print("=" * 50)
        print("Strategy C: Full End-to-End Training")
        print("⚠️  경고: 이 방법은 불안정할 수 있습니다!")
        print("=" * 50)

        # 전체 모델 동시 학습
        optimizer = torch.optim.Adam(
            self.model.parameters(),
            lr=5e-4
        )

        criterion_rec = nn.BCEWithLogitsLoss()
        criterion_pop = nn.MSELoss()

        for epoch in range(50):  # 많은 epoch 필요
            for batch in train_loader:
                outputs = self.model(batch)

                # Multi-task loss
                rec_loss = criterion_rec(
                    outputs['prediction'],
                    batch['label']
                )
                pop_loss = criterion_pop(
                    outputs['popularity'],
                    batch['popularity_target']
                )

                # 가중 합산
                loss = rec_loss + 0.1 * pop_loss

                optimizer.zero_grad()
                loss.backward()
                optimizer.step()

            if epoch % 5 == 0:
                val_loss = self.validate(val_loader)
                print(f"Epoch {epoch}: Val Loss = {val_loss:.4f}")

        print("✅ Strategy C 완료!")
        print("⚠️  주의: 인기도 예측 성능과 Baseline 성능을 확인하세요")
        return self.model
```

---

### 4.3 전략 선택 가이드

```python
# train.py
def main():
    parser = argparse.ArgumentParser()
    parser.add_argument('--strategy', type=str, default='stable_freeze',
                       choices=['stable_freeze', 'progressive_finetune', 'full_endtoend'])
    args = parser.parse_args()

    # 모델 초기화
    model = IntegratedRecommender(config)

    # 전략 선택
    if args.strategy == 'stable_freeze':
        trainer = StrategyA_StableFreeze(model, config)
    elif args.strategy == 'progressive_finetune':
        trainer = StrategyB_ProgressiveFinetune(model, config)
    elif args.strategy == 'full_endtoend':
        trainer = StrategyC_FullEndToEnd(model, config)

    # 학습 실행
    model = trainer.train(train_loader, val_loader)

    # 평가
    evaluate(model, test_loader)

# 실행 예시
# python train.py --strategy stable_freeze        # 기본, 추천
# python train.py --strategy progressive_finetune  # 실험적
# python train.py --strategy full_endtoend         # 고급, 비추천
```

---

## 5. 데이터 로딩 최적화

### 5.1 PyTorch Dataset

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
            'user_seq_pop': self.get_popularity_at_time(
                sample['user_seq'],
                sample['interaction_times']
            ),
            'target_item': sample['target_item'],
            'target_time': sample['target_time'],
            'label': sample['label'],
            'popularity_target': self.item_pop[
                sample['target_item'],
                sample['target_time']
            ]
        }
```

### 5.2 Batch Collation

```python
def collate_fn(batch):
    """가변 길이 시퀀스 처리"""
    user_seqs = [item['user_seq'] for item in batch]
    user_seqs_padded = pad_sequence(
        user_seqs,
        batch_first=True,
        padding_value=0
    )

    # ... 나머지 필드도 유사하게 처리

    return {
        'user_seq': user_seqs_padded,
        'mask': (user_seqs_padded != 0),
        # ...
    }
```

---

## 6. 평가 메트릭 구현

### 6.1 Recommendation Metrics

```python
def hit_rate_at_k(predictions, targets, k=10):
    """
    predictions: [batch, num_items] - 예측 점수
    targets: [batch] - 정답 아이템 인덱스
    """
    _, top_k = torch.topk(predictions, k, dim=1)
    hits = (top_k == targets.unsqueeze(1)).any(dim=1)
    return hits.float().mean().item()

def ndcg_at_k(predictions, targets, k=10):
    """NDCG@K 계산"""
    _, indices = torch.topk(predictions, k, dim=1)

    # 정답이 top-k에 있는 위치 찾기
    ranks = (indices == targets.unsqueeze(1)).nonzero(as_tuple=True)[1] + 1

    # DCG 계산
    dcg = 1.0 / torch.log2(ranks.float() + 1)

    # IDCG (최선의 경우)
    idcg = 1.0 / torch.log2(torch.tensor(2.0))

    ndcg = dcg / idcg
    return ndcg.mean().item()
```

### 6.2 Popularity Prediction Metrics

```python
def popularity_mae(pred_pop, true_pop):
    return torch.abs(pred_pop - true_pop).mean().item()

def popularity_correlation(pred_pop, true_pop):
    from scipy.stats import pearsonr, spearmanr

    pred_np = pred_pop.cpu().numpy()
    true_np = true_pop.cpu().numpy()

    pearson, _ = pearsonr(pred_np, true_np)
    spearman, _ = spearmanr(pred_np, true_np)

    return {'pearson': pearson, 'spearman': spearman}
```

---

## 7. 하이퍼파라미터 추천

### 7.1 모델 크기
```yaml
deepar:
  hidden_size: 128
  num_layers: 2
  dropout: 0.2

trendness:
  hidden_size: 256
  num_heads: 8
  num_layers: 4
  ffn_dim: 1024
  dropout: 0.3

baseline (SASRec):
  hidden_size: 128
  num_blocks: 2
  num_heads: 4
```

### 7.2 학습 설정
```yaml
training:
  batch_size: 128
  lr_deepar: 0.001
  lr_trendness: 0.0005
  lr_finetune: 0.0001
  lambda_pop: 0.1  # popularity loss weight

  stage1_epochs: 10
  stage2_epochs: 10
  stage3_epochs: 20

  early_stopping_patience: 5
  gradient_clip: 5.0
```

### 7.3 데이터 설정
```yaml
data:
  seq_len: 50  # user sequence length
  time_window: 7  # popularity 계산 윈도우 (일)
  train_ratio: 0.7
  valid_ratio: 0.1
  test_ratio: 0.2
```

---

## 8. 디버깅 팁

### 8.1 Gradient 체크
```python
for name, param in model.named_parameters():
    if param.grad is not None:
        print(f"{name}: grad_norm={param.grad.norm().item()}")
```

### 8.2 중간 출력 확인
```python
# Forward pass에서 중간값 확인
outputs = model(batch)
print(f"Alpha range: [{outputs['alpha'].min()}, {outputs['alpha'].max()}]")
print(f"Popularity range: [{outputs['popularity'].min()}, {outputs['popularity'].max()}]")
```

### 8.3 작은 데이터로 Sanity Check
- 전체 데이터의 1% 사용
- 1-2 epoch에 Loss가 감소하는지 확인
- Overfitting 테스트 (동일 배치 반복 학습)
