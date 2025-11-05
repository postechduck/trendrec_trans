# 학습 전략 분석 및 구현 가이드

> **TL;DR**: 3가지 학습 전략 제공 (기본: Strategy A - 안정적 Freeze 방식)
> - **Strategy A (기본, 추천)**: Stage 1-2만 (Freeze) - 안정적, PARE 비교 가능
> - **Strategy B (실험적)**: Stage 1-2-3 (Freeze → Fine-tuning) - 최고 성능 추구
> - **Strategy C (고급)**: End-to-end 전체 학습 - 데이터 많을 때만

---

## 1. PARE의 학습 방식 분석

### 📌 PARE 코드 분석 결과

#### **integrate.py 분석** (Line 432-434)
```python
for beta in [0, 0.1, 0.2, 0.3, 0.4, 0.5, 0.6, 0.7, 0.8, 0.9, 1.0]:
    for key in tqdm(model_result):
        model_result_proposed_2[key] = model_result[key] * beta + (1-beta) * (pred_pop)
```

**PARE의 방식**:
- ✅ **Baseline 모델을 먼저 학습하고 freeze**
- ✅ **PARE (인기도 모델)도 독립적으로 학습**
- ✅ **추론 시에만** β 값으로 가중 결합
- ❌ **β는 학습되지 않음** - Grid search로 최적값 탐색 (0~1, 0.1 간격)

#### **main.py 분석** (Line 271-291)
```python
# PARE 모델만 학습
pop_history_output, time_output, sideinfo_output, periodic_output, pred = model(...)

# 4개 모듈 + 최종 예측 모두에 대해 Loss 계산
loss_1 = criteria(pop_history_output.squeeze(), pop_gt)
loss_2 = criteria(time_output.squeeze(), pop_gt)
loss_3 = criteria(sideinfo_output.squeeze(), pop_gt)
loss_4 = criteria(periodic_output.squeeze(), pop_gt)
loss_all = criteria(pred.squeeze(), pop_gt)
loss = loss_1 + loss_2 + loss_3 + loss_4 + loss_all  # 모두 합산
```

**PARE의 학습**:
- 인기도 예측 모듈만 학습
- Baseline 모델과는 **완전히 분리**
- 가중 결합은 학습이 아닌 **Grid search**로 최적 β 탐색

---

## 2. 우리 아키텍처 vs PARE

### 📊 비교표

| 항목 | PARE | 우리 프로젝트 |
|------|------|--------------|
| **Baseline 모델** | 독립 학습 후 freeze | ? |
| **인기도 모델** | 독립 학습 | DeepAR + EMA |
| **가중치** | β (Grid search) | α (Trendness Model로 학습) |
| **결합 방식** | 추론 시 가중합 | Final Fusion에서 결합 |
| **End-to-end** | ❌ (분리 학습) | ? (선택 필요) |

### 🔍 핵심 차이점

**PARE**:
```
1. Baseline 학습 → freeze
2. PARE (인기도) 학습
3. 추론: β * baseline + (1-β) * popularity
   (β는 Grid search)
```

**우리**:
```
Option 1 (PARE 스타일):
1. Baseline 학습 → freeze
2. DeepAR + EMA 학습 → freeze
3. Trendness Model 학습 (α 예측)

Option 2 (End-to-end):
1. DeepAR + EMA 학습
2. Baseline + Trendness + Final Fusion 함께 학습
3. 또는 전체 모델 동시 학습
```

---

## 3. 학습 전략 제안

### 🎯 **추천 방법: Hybrid Approach**

#### **Stage 1: 독립 학습 (Warm-up)**
```python
# 1-1. Baseline 모델 독립 학습
baseline_optimizer = Adam(baseline.parameters())
for epoch in range(10):
    for batch in train_loader:
        loss = baseline_criterion(baseline(batch), labels)
        loss.backward()
        baseline_optimizer.step()

# 1-2. 인기도 모델 독립 학습
popularity_optimizer = Adam(
    list(deepar.parameters()) + list(ema.parameters())
)
for epoch in range(10):
    for batch in train_loader:
        ema_pred = ema(batch['popularity_history'])
        delta_p = deepar(batch)
        p_pop = ema_pred + delta_p
        loss = MSE(p_pop, batch['actual_popularity'])
        loss.backward()
        popularity_optimizer.step()
```

**장점**:
- 각 모듈이 자신의 task에 집중
- 안정적인 초기 학습
- PARE 논문과 비교 가능

---

#### **Stage 2: Trendness Model 학습 (Freeze 사용)**
```python
# Baseline, DeepAR, EMA freeze
for param in baseline.parameters():
    param.requires_grad = False
for param in deepar.parameters():
    param.requires_grad = False
for param in ema.parameters():
    param.requires_grad = False

# Trendness Model만 학습
trendness_optimizer = Adam(trendness.parameters())
for epoch in range(10):
    for batch in train_loader:
        # Frozen 모델들로 출력 생성
        y_baseline = baseline(batch)  # frozen
        p_pop = ema(batch) + deepar(batch)  # frozen

        # α 학습
        alpha = trendness(batch)
        y_final = (1 - alpha) * y_baseline + alpha * p_pop

        # 최종 추천 loss
        loss = BCE_or_MSE(y_final, batch['label'])
        loss.backward()
        trendness_optimizer.step()
```

**장점**:
- α가 안정적으로 학습됨
- 이미 학습된 모듈들이 망가지지 않음

---

#### **Stage 3: End-to-end Fine-tuning (선택)**
```python
# 전체 Unfreeze
for param in model.parameters():
    param.requires_grad = True

# 전체 모델 미세 조정
全체_optimizer = Adam(model.parameters(), lr=1e-5)  # 작은 LR
for epoch in range(5):
    for batch in train_loader:
        outputs = model(batch)  # 전체 forward

        # Multi-task loss
        rec_loss = BCE(outputs['prediction'], batch['label'])
        pop_loss = MSE(outputs['popularity'], batch['actual_pop'])

        loss = rec_loss + 0.1 * pop_loss  # auxiliary loss
        loss.backward()
        全체_optimizer.step()
```

**장점**:
- 모든 모듈이 최종 목표에 맞게 조정됨
- 더 높은 성능 기대

**위험**:
- 불안정할 수 있음
- 인기도 예측 성능이 떨어질 수 있음

---

## 4. 제안 및 권장사항

### ✅ **추천: 3-Stage Hybrid**

```python
# Stage 1: 독립 학습 (15 epochs)
train_baseline(epochs=10)
train_popularity_models(epochs=10)  # DeepAR + EMA

# Stage 2: Trendness 학습 (10 epochs, Freeze ON)
freeze(baseline, deepar, ema)
train_trendness(epochs=10)

# Stage 3: Fine-tuning (5 epochs, small LR)
unfreeze_all()
finetune_endtoend(epochs=5, lr=1e-5)
```

---

### 📊 **Freeze vs No-Freeze 비교**

#### **Freeze 사용 (PARE 스타일 + α 학습)**

**장점**:
- ✅ 안정적 학습
- ✅ 각 모듈의 성능 유지
- ✅ 디버깅 쉬움
- ✅ PARE와 공정한 비교 가능

**단점**:
- ❌ 최적화 여지 남음
- ❌ 모듈 간 상호작용 제한적

**추천 상황**:
- 데이터가 충분하지 않을 때
- 안정성이 중요할 때
- 먼저 baseline 결과 확보하고 싶을 때

---

#### **No-Freeze (End-to-end 학습)**

**장점**:
- ✅ 최적 성능 가능성
- ✅ 모듈 간 상호작용 학습
- ✅ 최종 목표에 집중

**단점**:
- ❌ 학습 불안정
- ❌ 인기도 예측 성능 저하 가능
- ❌ Baseline 모델이 망가질 수 있음
- ❌ 하이퍼파라미터 튜닝 어려움

**추천 상황**:
- 데이터가 충분할 때
- Stage 1-2 후 추가 성능 향상 원할 때
- 실험적으로 시도해볼 때

---

## 5. 최종 권장 전략

### 🎯 **권장: Progressive Training**

```
Phase 1 (안정적 기반 구축):
├─ Baseline 독립 학습
└─ DeepAR + EMA 독립 학습
   → 각 모듈의 성능 확보

Phase 2 (가중치 학습):
├─ Freeze: Baseline, DeepAR, EMA
└─ Trendness Model 학습
   → α가 안정적으로 학습됨

Phase 3 (선택적 미세 조정):
├─ Unfreeze all (작은 LR)
└─ End-to-end fine-tuning
   → 최종 성능 극대화 (optional)
```

---

### 📌 **실험 제안**

**Ablation Study**:
1. **Baseline only**
2. **Popularity only** (PARE 스타일)
3. **Fixed β** (Grid search, PARE 방식)
4. **Learned α** (Freeze, 우리 방식)
5. **Learned α + Fine-tuning** (우리 방식 + Stage 3)

이를 통해:
- PARE와 공정한 비교
- α 학습의 효과 검증
- Fine-tuning의 효과 검증

---

## 6. 구현 코드 스니펫

```python
class TrainingPipeline:
    def __init__(self, model, config):
        self.model = model
        self.config = config

    def stage1_warmup(self):
        """Stage 1: 독립 학습"""
        print("Stage 1: Warming up baseline and popularity models...")

        # Baseline 학습
        self._train_module(
            module=self.model.baseline,
            epochs=10,
            lr=1e-3,
            task="recommendation"
        )

        # Popularity 학습
        self._train_module(
            module=[self.model.deepar, self.model.ema],
            epochs=10,
            lr=1e-3,
            task="popularity_prediction"
        )

    def stage2_trendness(self):
        """Stage 2: Trendness 학습 (Freeze)"""
        print("Stage 2: Training trendness model (frozen base models)...")

        # Freeze
        self._freeze(self.model.baseline)
        self._freeze(self.model.deepar)
        self._freeze(self.model.ema)

        # Trendness 학습
        self._train_module(
            module=self.model.trendness,
            epochs=10,
            lr=5e-4,
            task="alpha_learning"
        )

    def stage3_finetune(self, enable=True):
        """Stage 3: Fine-tuning (optional)"""
        if not enable:
            print("Stage 3: Skipped (disabled)")
            return

        print("Stage 3: End-to-end fine-tuning...")

        # Unfreeze all
        self._unfreeze_all()

        # Fine-tune
        self._train_module(
            module=self.model,
            epochs=5,
            lr=1e-5,  # 작은 LR
            task="endtoend"
        )
```

---

## 7. 세 가지 학습 전략 (구현 옵션)

### 🎯 **Strategy A: Stable Freeze (기본, 추천)** ⭐

**구성**: Stage 1 + Stage 2 (max epochs: 100, early stopping)

```python
# config.yaml
training_strategy: "stable_freeze"  # 기본값

# 실행
python train.py --strategy stable_freeze
```

**Epoch 설정**:
- Stage 1-1 (Baseline): max 100 epochs, early stopping patience=10
- Stage 1-2 (Popularity): max 100 epochs, early stopping patience=10
- Stage 2 (Trendness): max 50 epochs, early stopping patience=7
- **실제 학습 시간**: Early stopping으로 자동 조절

**특징**:
- ✅ **가장 안정적**
- ✅ PARE와 공정한 비교 가능
- ✅ 각 모듈 성능 보장
- ✅ 디버깅 쉬움
- ✅ Early stopping으로 과적합 방지
- ✅ 자동으로 최적 시점 선택

**추천 대상**:
- 첫 구현 시
- 데이터가 제한적일 때
- PARE 논문과 비교하고 싶을 때
- 안정적인 baseline 결과가 필요할 때

**예상 성능**: Baseline 대비 +2~5% 향상

---

### 🚀 **Strategy B: Progressive Fine-tuning (실험적)**

**구성**: Stage 1 + Stage 2 + Stage 3 (max epochs: 150, early stopping)

```python
# config.yaml
training_strategy: "progressive_finetune"

# 실행
python train.py --strategy progressive_finetune
```

**Epoch 설정**:
- Stage 1-2: Strategy A와 동일
- Stage 3 (Fine-tuning): max 30 epochs, early stopping patience=5
- **실제 학습 시간**: Early stopping으로 자동 조절

**특징**:
- ✅ **최고 성능 가능성**
- ✅ Strategy A의 안정성 + 추가 최적화
- ✅ Early stopping으로 과적합 방지
- ⚠️ 약간의 불안정성 위험
- ⚠️ 학습 시간 증가 가능
- ⚠️ 하이퍼파라미터 튜닝 필요

**추천 대상**:
- Strategy A로 좋은 결과 얻은 후
- 추가 0.5~1% 성능 향상 원할 때
- 충분한 데이터 있을 때
- 실험 시간 여유 있을 때

**예상 성능**: Baseline 대비 +3~6% 향상 (Strategy A보다 +0.5~1%)

---

### ⚡ **Strategy C: Full End-to-End (고급)**

**구성**: 전체 모델 동시 학습 (max 200 epochs, early stopping)

```python
# config.yaml
training_strategy: "full_endtoend"

# 실행
python train.py --strategy full_endtoend
```

**Epoch 설정**:
- max 200 epochs, early stopping patience=15
- **실제 학습 시간**: Early stopping으로 자동 조절
- 많은 epoch 필요 (모듈 간 상호작용 학습)

**특징**:
- ✅ **이론적 최적 성능**
- ✅ 모듈 간 상호작용 최대화
- ✅ Early stopping으로 어느 정도 안정화
- ❌ **매우 불안정 가능성**
- ❌ 인기도 예측 성능 저하 가능
- ❌ Baseline 모델 망가질 수 있음
- ❌ 하이퍼파라미터 튜닝 매우 어려움
- ❌ 긴 학습 시간 가능

**추천 대상**:
- 매우 큰 데이터셋 (>1M interactions)
- 고급 사용자
- 연구 목적 실험
- **일반적으로 비추천**

**예상 성능**: 불확실 (최악의 경우 Baseline보다 낮을 수도 있음)

---

## 8. 전략별 비교표

| 항목 | Strategy A (기본) | Strategy B (실험적) | Strategy C (고급) |
|------|------------------|---------------------|------------------|
| **학습 방식** | Stage 1-2 (Freeze) | Stage 1-2-3 (Freeze→Fine-tune) | Full End-to-end |
| **안정성** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐ |
| **성능** | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ (불확실) |
| **Max Epochs** | 100+100+50 | +30 (Fine-tune) | 200 |
| **Early Stopping** | patience=10/10/7 | +5 (Fine-tune) | patience=15 |
| **실제 학습 시간** | 자동 조절 | 자동 조절 | 자동 조절 |
| **디버깅** | 쉬움 | 보통 | 어려움 |
| **데이터 요구량** | 적음 | 중간 | 많음 |
| **PARE 비교** | 가능 | 가능 | 어려움 |
| **권장도** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐ |

---

## 9. 구현 코드 (3가지 전략 + Early Stopping)

### Early Stopping 구현

```python
class EarlyStopping:
    """Early Stopping to prevent overfitting"""

    def __init__(self, patience=10, min_delta=0.0, mode='min'):
        """
        Args:
            patience: epochs to wait for improvement
            min_delta: minimum change to qualify as improvement
            mode: 'min' for loss, 'max' for accuracy
        """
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
                print(f"  ⚠️ Early stopping triggered! Best epoch: {self.best_epoch}")
                return True

        return False
```

---

### 전략 선택 가능한 TrainingPipeline

```python
class TrainingPipeline:
    def __init__(self, model, config):
        self.model = model
        self.config = config
        self.strategy = config.training_strategy  # 'stable_freeze', 'progressive_finetune', 'full_endtoend'

    def train(self):
        """선택된 전략에 따라 학습 실행"""
        if self.strategy == "stable_freeze":
            return self.strategy_a_stable_freeze()
        elif self.strategy == "progressive_finetune":
            return self.strategy_b_progressive()
        elif self.strategy == "full_endtoend":
            return self.strategy_c_endtoend()
        else:
            raise ValueError(f"Unknown strategy: {self.strategy}")

    # ========================================
    # Strategy A: Stable Freeze (기본, 추천)
    # ========================================
    def strategy_a_stable_freeze(self):
        """Strategy A: Stage 1-2만 (안정적)"""
        print("=" * 50)
        print("Strategy A: Stable Freeze Training")
        print("=" * 50)

        # Stage 1: 독립 학습
        self.stage1_warmup()

        # Stage 2: Trendness 학습 (Freeze)
        self.stage2_trendness(freeze=True)

        print("✅ Strategy A 완료!")
        print("추천: 이 모델로 평가 후, 필요 시 Strategy B 시도")
        return self.model

    # ========================================
    # Strategy B: Progressive Fine-tuning
    # ========================================
    def strategy_b_progressive(self):
        """Strategy B: Stage 1-2-3 (최고 성능 추구)"""
        print("=" * 50)
        print("Strategy B: Progressive Fine-tuning")
        print("=" * 50)

        # Stage 1: 독립 학습
        self.stage1_warmup()

        # Stage 2: Trendness 학습 (Freeze)
        self.stage2_trendness(freeze=True)

        # Stage 3: Fine-tuning
        self.stage3_finetune(enable=True)

        print("✅ Strategy B 완료!")
        return self.model

    # ========================================
    # Strategy C: Full End-to-End (고급)
    # ========================================
    def strategy_c_endtoend(self):
        """Strategy C: 전체 동시 학습 (Early Stopping)"""
        print("=" * 50)
        print("Strategy C: Full End-to-End Training")
        print("⚠️  경고: 이 방법은 불안정할 수 있습니다!")
        print("=" * 50)

        # 전체 모델 동시 학습
        print("전체 모델 End-to-end 학습 시작 (max 200 epochs, patience=15)...")
        optimizer = Adam(self.model.parameters(), lr=5e-4)

        # Early Stopping 초기화
        early_stopping = EarlyStopping(patience=15, mode='min')

        for epoch in range(200):  # max 200 epochs
            # Training epoch
            train_loss = 0
            for batch in self.train_loader:
                # 전체 forward
                outputs = self.model(batch)

                # Multi-task loss
                rec_loss = BCE(outputs['prediction'], batch['label'])
                pop_loss = MSE(outputs['popularity'], batch['actual_pop'])

                # 가중 합산
                loss = rec_loss + 0.1 * pop_loss

                loss.backward()
                optimizer.step()
                train_loss += loss.item()

            # Validation
            val_loss = self.validate()

            # Early Stopping 체크
            if early_stopping(val_loss, epoch):
                print(f"  ✅ Early stopped at epoch {epoch} (best: {early_stopping.best_epoch})")
                break

            if epoch % 5 == 0:
                print(f"Epoch {epoch}/200: Train Loss = {train_loss:.4f}, Val Loss = {val_loss:.4f}")

        print("✅ Strategy C 완료!")
        print("⚠️  주의: 인기도 예측 성능과 Baseline 성능을 확인하세요")
        return self.model

    # ========================================
    # 공통 Stage 함수들
    # ========================================
    def stage1_warmup(self):
        """Stage 1: 독립 학습 (Early Stopping)"""
        print("\n[Stage 1] Warming up baseline and popularity models...")

        # Baseline 학습
        print("  - Training Baseline Model (max 100 epochs, patience=10)...")
        self._train_module(
            module=self.model.baseline,
            max_epochs=100,
            lr=1e-3,
            task="recommendation",
            early_stopping_patience=10
        )

        # Popularity 학습 (DeepAR + EMA)
        print("  - Training Popularity Models (max 100 epochs, patience=10)...")
        self._train_module(
            module=[self.model.deepar, self.model.ema],
            max_epochs=100,
            lr=1e-3,
            task="popularity_prediction",
            early_stopping_patience=10
        )
        print("✅ Stage 1 완료!\n")

    def stage2_trendness(self, freeze=True):
        """Stage 2: Trendness 학습 (Early Stopping)"""
        print("\n[Stage 2] Training Trendness Model...")

        if freeze:
            print("  - Freezing Baseline, DeepAR, EMA...")
            self._freeze(self.model.baseline)
            self._freeze(self.model.deepar)
            self._freeze(self.model.ema)

        # Trendness 학습
        print("  - Training Trendness Model (max 50 epochs, patience=7)...")
        self._train_module(
            module=self.model.trendness,
            max_epochs=50,
            lr=5e-4,
            task="alpha_learning",
            early_stopping_patience=7
        )
        print("✅ Stage 2 완료!\n")

    def stage3_finetune(self, enable=True):
        """Stage 3: Fine-tuning (Early Stopping)"""
        if not enable:
            print("[Stage 3] Skipped (disabled)")
            return

        print("\n[Stage 3] End-to-end Fine-tuning...")

        # Unfreeze all
        print("  - Unfreezing all modules...")
        self._unfreeze_all()

        # Fine-tune
        print("  - Fine-tuning (max 30 epochs, patience=5, small LR)...")
        self._train_module(
            module=self.model,
            max_epochs=30,
            lr=1e-5,  # 작은 LR
            task="endtoend",
            early_stopping_patience=5
        )
        print("✅ Stage 3 완료!\n")

    # 헬퍼 함수들
    def _freeze(self, module):
        for param in module.parameters():
            param.requires_grad = False

    def _unfreeze_all(self):
        for param in self.model.parameters():
            param.requires_grad = True

    def _train_module(self, module, max_epochs, lr, task, early_stopping_patience):
        """모듈 학습 with Early Stopping"""
        optimizer = Adam(module.parameters() if not isinstance(module, list)
                        else sum([list(m.parameters()) for m in module], []),
                        lr=lr)

        # Early Stopping 초기화
        early_stopping = EarlyStopping(patience=early_stopping_patience, mode='min')

        for epoch in range(max_epochs):
            # Training
            train_loss = self._train_epoch(module, optimizer, task)

            # Validation
            val_loss = self._validate_epoch(module, task)

            # Early Stopping 체크
            if early_stopping(val_loss, epoch):
                print(f"  ✅ Early stopped at epoch {epoch} (best: {early_stopping.best_epoch})")
                break

            if epoch % 5 == 0:
                print(f"  Epoch {epoch}/{max_epochs}: Train Loss={train_loss:.4f}, Val Loss={val_loss:.4f}")

        return early_stopping.best_epoch

    def _train_epoch(self, module, optimizer, task):
        # 실제 학습 로직 (생략)
        pass

    def _validate_epoch(self, module, task):
        # 실제 검증 로직 (생략)
        pass
```

---

## 10. 사용 예시

### config.yaml 설정

```yaml
# 학습 전략 선택 (기본값: stable_freeze)
training_strategy: "stable_freeze"  # 'stable_freeze', 'progressive_finetune', 'full_endtoend'

# Early Stopping 설정
early_stopping:
  min_delta: 0.0001  # 개선으로 인정할 최소 변화량
  mode: "min"        # 'min' for loss, 'max' for metrics

# Strategy A (기본, 추천)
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

# Strategy B (실험적)
progressive_finetune:
  # Stage 1-2는 Strategy A와 동일
  stage3_finetune:
    max_epochs: 30
    lr: 1e-5
    patience: 5

# Strategy C (고급, 비추천)
full_endtoend:
  max_epochs: 200
  lr: 5e-4
  patience: 15
  pop_loss_weight: 0.1
```

### 실행 방법

```bash
# Strategy A (기본, 추천)
python train.py --strategy stable_freeze

# Strategy B (실험적)
python train.py --strategy progressive_finetune

# Strategy C (고급, 비추천)
python train.py --strategy full_endtoend
```

---

## 11. 실험 권장 순서

### 📋 Step-by-Step 가이드

**1단계: Strategy A로 baseline 확보**
```bash
python train.py --strategy stable_freeze
python evaluate.py --model checkpoints/stable_freeze.pt
```
- 결과를 기록하고 분석
- PARE와 비교

**2단계: Ablation Study**
```bash
# Baseline만
python evaluate.py --model checkpoints/baseline_only.pt

# Popularity만
python evaluate.py --model checkpoints/popularity_only.pt

# PARE 스타일 (Grid search β)
python evaluate.py --use_grid_search --beta_range 0.0 1.0 0.1

# 우리 방법 (Learned α)
python evaluate.py --model checkpoints/stable_freeze.pt
```

**3단계: (선택) Strategy B로 성능 향상 시도**
```bash
python train.py --strategy progressive_finetune
python evaluate.py --model checkpoints/progressive_finetune.pt
```
- Strategy A와 비교
- 개선이 있는지 확인

**4단계: (선택) Strategy C 실험**
```bash
# 데이터가 충분하고 시간이 있을 때만
python train.py --strategy full_endtoend
python evaluate.py --model checkpoints/full_endtoend.pt
```
- 주의: 결과가 나쁠 수 있음

---

## 12. 최종 권장사항

### ✅ **기본 추천: Strategy A**

**대부분의 경우 Strategy A로 충분합니다:**
1. ✅ 안정적이고 예측 가능한 결과
2. ✅ PARE와 공정한 비교
3. ✅ 각 모듈의 성능 보장
4. ✅ 짧은 학습 시간
5. ✅ 쉬운 디버깅

**Strategy B를 시도할 조건:**
- Strategy A로 좋은 결과 확보
- 추가 성능 향상 필요
- 충분한 실험 시간

**Strategy C는 비추천:**
- 매우 불안정
- 대부분의 경우 Strategy A/B보다 나쁜 결과
- 연구 목적으로만 시도

---

## 13. 결론

### **핵심 요약**:
1. ⭐ **기본으로 Strategy A 사용** (Stage 1-2, Freeze)
2. 🚀 **실험적으로 Strategy B 시도** (Stage 1-2-3, Fine-tuning)
3. ⚠️ **Strategy C는 특수한 경우만** (Full End-to-end)
4. ✅ **Ablation Study**로 각 전략 효과 검증
5. ✅ **PARE와 비교** (Fixed β vs Learned α)

**구현 우선순위**:
```
1순위: Strategy A 구현 및 평가 ⭐⭐⭐⭐⭐
2순위: Ablation Study 실험    ⭐⭐⭐⭐⭐
3순위: Strategy B 구현 및 비교 ⭐⭐⭐⭐
4순위: Strategy C 실험         ⭐⭐ (선택)
```

이 가이드를 따라하면 **안정적이면서도 높은 성능**을 달성할 수 있습니다!
