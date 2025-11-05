# Claude - TrendRec 프로젝트 워크플로우 가이드

> **작성일**: 2025-11-05
> **목적**: Claude가 프로젝트 진행 시 참조할 전체 워크플로우 및 규칙

---

## 📋 워크플로우 개요

### 1. 작업 흐름
```
1. tdd/{phase_name}.md 확인 → 할 일 파악
2. main에서 코드 작업 수행
3. 작업 완료 시:
   - Git commit (메시지에 완료 시간 명시)
   - worklog/{YYYYMMDD_HHMM}.md 생성 (완료 내역 기록)
   - nextwork/{YYYYMMDD_HHMM}.md 생성 (다음 작업 계획)
4. tdd 파일의 해당 task를 체크 완료 표시
5. 다음 task로 이동
```

---

## 📁 디렉토리 구조

```
trendrec/
├── claude.md              # 이 파일 - 전체 워크플로우 가이드
│
├── tdd/                   # Test-Driven Development 체크리스트
│   ├── phase1_environment.md
│   ├── phase2_basic_modules.md
│   ├── phase3_core_modules.md
│   ├── phase4_training.md
│   ├── phase5_amazon.md
│   └── phase6_optimization.md
│
├── worklog/               # 완료 작업 기록
│   ├── 20251105_1430.md  # 파일명 = 완료 시간
│   ├── 20251105_1635.md
│   └── ...
│
├── nextwork/              # 다음 작업 계획
│   ├── 20251105_1430.md  # 파일명 = 계획 작성 시간
│   ├── 20251105_1635.md
│   └── ...
│
├── plan/                  # 프로젝트 계획 문서 (기존, 읽기 전용)
├── docs/                  # 기술 문서 (기존, 읽기 전용)
├── framework/             # 프레임워크 다이어그램 (기존, 읽기 전용)
│
├── main/                  # ⚠️ 소스 코드 (모든 코드는 여기에)
│   ├── data/             # 데이터 처리 모듈
│   ├── models/           # 모델 구현
│   ├── train/            # 학습 로직
│   ├── evaluation/       # 평가 메트릭
│   └── utils/            # 유틸리티
│
├── configs/               # 설정 파일 (구현 예정)
├── experiments/           # 실험 스크립트 (구현 예정)
├── tests/                 # 테스트 코드 (구현 예정)
├── notebooks/             # 분석 노트북 (구현 예정)
├── checkpoints/           # 모델 체크포인트 (구현 예정)
└── results/               # 실험 결과 (구현 예정)
```

---

## 🚨 중요 규칙 (CRITICAL RULES)

### 📂 파일 수정 규칙
**⚠️ 절대 수정 금지 (READ-ONLY)**:
- `plan/` 폴더의 모든 파일 (참고용, 읽기만 가능)
- `docs/` 폴더의 모든 파일 (참고용, 읽기만 가능)
- `framework/` 폴더의 모든 파일 (참고용, 읽기만 가능)
- `PARE-main/` 폴더의 모든 파일 (참고용, 읽기만 가능)

**✅ 수정/추가 가능**:
- `main/` 폴더 (모든 소스 코드) ⚠️ **중요: src/가 아닌 main/ 사용**
- `configs/` 폴더 (설정 파일)
- `experiments/` 폴더 (실험 스크립트)
- `tests/` 폴더 (테스트 코드)
- `notebooks/` 폴더 (분석 노트북)
- `tdd/` 폴더 (TDD 체크리스트 업데이트 가능)
- `worklog/`, `nextwork/` 폴더

**📝 새 문서 추가 가능** (원본 수정 안됨):
- `plan/` 폴더에 새 파일 추가 가능 (예: `plan/10_new_findings.md`)
- `docs/` 폴더에 새 파일 추가 가능 (예: `docs/implementation_notes.md`)

### 🎯 작업 위치
**모든 코딩 작업은 main 브랜치에서 수행**:
- Feature branch 사용 안함
- Main에서 직접 commit
- TDD task 단위로 commit

### 📦 Commit 대상
**Main 폴더에 있는 파일만 commit**:
```bash
# ✅ Commit 대상
git add main/         # ⚠️ 모든 소스 코드는 main/ 안에
git add configs/
git add experiments/
git add tests/
git add tdd/
git add worklog/
git add nextwork/
git add README.md requirements.txt

# ❌ Commit 제외 (원본 문서)
# plan/, docs/, framework/, PARE-main/는 commit 안함
```

---

## 🔄 Git Commit 규칙

### Commit 메시지 포맷
```
[Phase{N}] {작업 내용} - {완료시간}

예시:
[Phase1] Add data preprocessing pipeline - 2025-11-05 14:30
[Phase2] Implement EMA module - 2025-11-05 16:45
[Phase3] Complete Trendness Model - 2025-11-06 10:20
```

### Commit 타이밍
- 각 TDD task 완료 시
- 의미있는 기능 단위 완료 시
- 테스트 통과 확인 후
- Main 브랜치에만 commit

---

## 📝 worklog 파일 형식

**파일명**: `YYYYMMDD_HHMM.md` (완료 시간)

**내용 구조**:
```markdown
# Work Log - {날짜} {시간}

## 완료한 작업
- [Phase{N}] {작업명}
- 상세 설명

## 작업 시간
- 시작: YYYY-MM-DD HH:MM
- 종료: YYYY-MM-DD HH:MM
- 소요: {N}시간 {M}분

## 주요 변경사항
- 파일1: {변경 내용}
- 파일2: {변경 내용}

## 이슈 및 해결
- 이슈: {문제점}
- 해결: {해결 방법}

## 다음 작업
- {다음에 할 일}

## Git Commit
- Commit Hash: {hash}
- Commit Message: {message}
```

---

## 🎯 nextwork 파일 형식

**파일명**: `YYYYMMDD_HHMM.md` (계획 작성 시간)

**내용 구조**:
```markdown
# Next Work Plan - {날짜} {시간}

## 다음 세션 목표
- Phase{N}: {목표}

## 우선순위별 작업
### 🔴 High Priority (필수)
- [ ] Task 1
- [ ] Task 2

### 🟡 Medium Priority (권장)
- [ ] Task 3
- [ ] Task 4

### 🟢 Low Priority (선택)
- [ ] Task 5

## 예상 소요 시간
- Task 1: {N}시간
- Task 2: {M}시간
- 총합: {T}시간

## 필요한 자료/참고사항
- 문서: {링크}
- 코드: {경로}

## 시간대별 계획
- 00:00 - 01:00: {작업 내용}
- 01:00 - 02:30: {작업 내용}
```

---

## 🎯 TDD 파일 작성 규칙

### 파일 구조
```markdown
# Phase {N}: {제목}

## 개요
- 목표: {목표}
- 예상 시간: {시간}
- 의존성: {이전 Phase 완료 필요}

## Tasks

### Step {N}.{M}: {작업명}
- [ ] Subtask 1
- [ ] Subtask 2
- [ ] Subtask 3

**예상 시간**: {시간}

**체크 포인트**:
- [ ] 코드 작성 완료
- [ ] 테스트 통과
- [ ] 문서화 완료

**참고 자료**:
- docs/{파일명}
- plan/{파일명}

---

## 완료 조건
- [ ] 모든 tasks 완료
- [ ] 테스트 통과
- [ ] Git commit 완료
- [ ] worklog 작성 완료
- [ ] nextwork 작성 완료
```

---

## 📚 주요 참고 문서

### 프로젝트 계획
- `plan/01_project_overview.md` - 프로젝트 개요
- `plan/02_architecture_details.md` - 아키텍처 설계
- `plan/03_implementation_steps.md` - 구현 단계
- `plan/07_training_strategy_analysis.md` - 학습 전략 분석
- `plan/08_training_strategy_update_summary.md` - 학습 전략 요약
- `plan/09_early_stopping_update.md` - Early Stopping 가이드

### 기술 문서
- `docs/technical_implementation.md` - 구현 가이드 (코드 예시)
- `docs/project_structure.md` - 프로젝트 구조
- `docs/references.md` - 참고 논문 및 자료

### 프레임워크 다이어그램
- `framework/framework_fig1.png` - 전체 아키텍처
- `framework/framework_fig2.png` - DeepAR 세부 구조
- `framework/framework_fig3.png` - Trendness Model 구조
- `framework/framework_fig4.png` - 최종 프레임워크 제안

---

## 🎓 핵심 개념 요약

### 최종 예측 수식
```
y_new(u, i, T) = (1 - α) × y_baseline + α × p^(T,i)

여기서:
- y_baseline: Baseline 모델의 개인화 추천 점수
- p^(T,i): 예측 인기도 = EMA + DeepAR
- α: Trendness Model이 학습한 사용자 가중치
```

### 6개 모듈
1. **DeepAR**: 인기도 변화량 예측 (Δp)
2. **EMA**: 인기도 평균치 예측 (p_status)
3. **Popularity Fusion**: p^(T,i) = EMA + DeepAR
4. **Baseline**: 개인화 추천 (SASRec 기본, 확장 가능)
5. **Trendness Model**: α 학습 (Transformer)
6. **Final Fusion**: 최종 결합

### 학습 전략 (기본: Strategy A)
```
Stage 1-1: Baseline 학습 (max 100 epochs, patience=10)
Stage 1-2: DeepAR + EMA 학습 (max 100 epochs, patience=10)
Stage 2: Trendness 학습 with Freeze (max 50 epochs, patience=7)
```

---

## 🔧 확장성 설계 원칙 (Extensibility)

### 🎯 Baseline Model 확장성
**기본**: SASRec (Self-Attentive Sequential Recommendation)

**확장 가능 구조**:
```python
# main/models/baseline.py - Abstract Base Class
class BaselineModel(nn.Module):
    """Base class for all baseline recommender models"""
    def __init__(self, config):
        pass

    def forward(self, user_seq):
        """
        Args:
            user_seq: [batch, seq_len] - user interaction sequence
        Returns:
            scores: [batch, num_items] - recommendation scores
        """
        raise NotImplementedError

# main/models/sasrec.py - Default Implementation
class SASRec(BaselineModel):
    """SASRec baseline (default)"""
    pass

# main/models/bert4rec.py - Alternative (확장)
class BERT4Rec(BaselineModel):
    """BERT4Rec baseline (alternative)"""
    pass

# main/models/gru4rec.py - Alternative (확장)
class GRU4Rec(BaselineModel):
    """GRU4Rec baseline (alternative)"""
    pass
```

**설정 파일로 선택**:
```yaml
# configs/model_config.yaml
baseline:
  type: "sasrec"  # 또는 "bert4rec", "gru4rec", "pare"
  hidden_size: 128
  num_layers: 2
```

**사용 방법**:
```python
# 자동으로 올바른 모델 로드
baseline = create_baseline_model(config.baseline.type, config)
```

### 📊 Dataset 확장성
**기본**: Douban Movie Dataset

**확장 가능 구조**:
```python
# main/data/base_dataset.py - Abstract Base Class
class BaseRecommendationDataset(Dataset):
    """Base class for all recommendation datasets"""
    def __init__(self, config):
        pass

    def load_data(self):
        raise NotImplementedError

    def preprocess(self):
        raise NotImplementedError

# main/data/douban_dataset.py - Default
class DoubanDataset(BaseRecommendationDataset):
    """Douban Movie Dataset"""
    pass

# main/data/amazon_dataset.py - Extension
class AmazonDataset(BaseRecommendationDataset):
    """Amazon Product Dataset"""
    pass

# main/data/yelp_dataset.py - Extension (미래)
class YelpDataset(BaseRecommendationDataset):
    """Yelp Business Dataset"""
    pass
```

**Factory Pattern 사용**:
```python
# main/data/dataset_factory.py
def create_dataset(dataset_name, config):
    datasets = {
        'douban': DoubanDataset,
        'amazon': AmazonDataset,
        'yelp': YelpDataset,
        # 새 데이터셋 추가 용이
    }
    return datasets[dataset_name](config)
```

### 🔌 확장 포인트 (Extension Points)
1. **Baseline Models**: `main/models/baseline.py` 상속
2. **Datasets**: `main/data/base_dataset.py` 상속
3. **Training Strategies**: `main/train/base_strategy.py` 상속
4. **Evaluation Metrics**: `main/evaluation/metrics.py`에 함수 추가
5. **Popularity Predictors**: DeepAR 외 다른 시계열 모델 추가 가능

---

## 📊 PARE 비교 실험 설정

### 🎯 비교 목표
우리 모델 vs PARE 성능 비교를 통한 개선점 검증

### 📋 비교 항목
1. **Recommendation Performance**
   - Hit Rate@5, @10, @20
   - NDCG@5, @10, @20
   - MRR (Mean Reciprocal Rank)

2. **Popularity Prediction**
   - MAE (Mean Absolute Error)
   - RMSE (Root Mean Squared Error)
   - Correlation (Pearson, Spearman)

3. **Personalization vs Popularity**
   - α 분포 분석
   - PARE의 β (Grid search) vs 우리의 α (Learned)

### 🔬 실험 구성
```python
# experiments/compare_with_pare.py
def run_pare_comparison():
    """
    PARE와의 성능 비교 실험
    """
    # 1. PARE 스타일 실험 (Fixed β)
    results_pare_style = {}
    for beta in [0.0, 0.1, 0.2, ..., 1.0]:
        # Fixed β로 결합
        y_pred = (1 - beta) * y_baseline + beta * p_popularity
        results_pare_style[beta] = evaluate(y_pred, y_true)

    # 2. 우리 모델 (Learned α)
    results_ours = train_and_evaluate(
        model=IntegratedRecommender,
        strategy='stable_freeze'
    )

    # 3. 비교 분석
    compare_results(results_pare_style, results_ours)
```

### 📈 Baseline Configurations
**PARE 재현**:
```yaml
# configs/baseline_pare.yaml
model:
  type: "pare"
  use_personalization: false  # 비개인화

fusion:
  type: "grid_search"  # β를 0~1 범위에서 탐색
  beta_range: [0.0, 0.1, 0.2, 0.3, 0.4, 0.5, 0.6, 0.7, 0.8, 0.9, 1.0]
```

**우리 모델**:
```yaml
# configs/baseline_ours.yaml
model:
  type: "integrated"
  baseline: "sasrec"  # 개인화

fusion:
  type: "learned"  # α를 Trendness Model로 학습
```

### 📊 Ablation Study 포함
1. **Baseline only** (α=0 or β=0)
2. **Popularity only** (α=1 or β=1) - PARE와 동일
3. **Fixed β** (Grid search) - PARE 방식
4. **Learned α** (Trendness Model) - 우리 방식
5. **Personalized + Popularity** (Full model) - 최종 모델

### 🎯 평가 스크립트
```python
# main/evaluation/pare_comparison.py
class PAREComparison:
    def __init__(self, model, pare_results):
        self.model = model
        self.pare_results = pare_results

    def compare_metrics(self):
        """메트릭 비교"""
        pass

    def analyze_alpha_vs_beta(self):
        """α (학습) vs β (Grid search) 분석"""
        pass

    def generate_report(self):
        """비교 리포트 생성"""
        pass
```

### 📝 결과 문서 형식
```markdown
# PARE Comparison Results

## Performance Comparison
| Method | HR@10 | NDCG@10 | MRR |
|--------|-------|---------|-----|
| Baseline only | X.XX | X.XX | X.XX |
| PARE (β=0.5) | X.XX | X.XX | X.XX |
| PARE (best β) | X.XX | X.XX | X.XX |
| Ours (Learned α) | X.XX | X.XX | X.XX |

## Analysis
- α vs β 분포 비교
- 개인화 효과 분석
- 인기도 예측 정확도 비교
```

---

## 🔍 작업 시 체크리스트

### 코드 작성 전
- [ ] TDD 파일에서 현재 task 확인
- [ ] 관련 문서 읽기 (plan/, docs/)
- [ ] 필요한 참고 코드 확인 (PARE-main/)

### 코드 작성 중
- [ ] 코드 주석 작성 (설명, 입력/출력 shape)
- [ ] Type hints 추가
- [ ] Docstring 작성

### 코드 작성 후
- [ ] 테스트 코드 작성 및 실행
- [ ] Git commit (시간 명시)
- [ ] worklog 작성
- [ ] nextwork 작성
- [ ] TDD 파일 체크 업데이트

---

## 🐛 디버깅 가이드

### 일반적인 문제
1. **Shape mismatch**: 입력/출력 shape 확인
2. **Gradient 폭발/소실**: Gradient clipping, learning rate 조정
3. **메모리 부족**: Batch size 줄이기
4. **학습 불안정**: Early stopping, learning rate 감소

### 디버깅 순서
1. 작은 데이터로 sanity check
2. 중간 출력 확인 (print, logging)
3. Gradient 확인
4. Loss가 감소하는지 확인

---

## 📊 Phase별 마일스톤

### Phase 1: 환경 설정 (예상 3-4시간)
- [ ] Python 환경 구축
- [ ] 데이터 전처리 완료
- [ ] 인기도 시계열 구축

### Phase 2: 기본 모듈 (예상 8-10시간)
- [ ] EMA Module
- [ ] DeepAR Module
- [ ] Baseline Model

### Phase 3: 핵심 모듈 (예상 8-10시간)
- [ ] Trendness Model
- [ ] Integration Module

### Phase 4: 학습 및 평가 (예상 9-12시간)
- [ ] Strategy A 구현
- [ ] 평가 메트릭
- [ ] Ablation Study

### Phase 5: Amazon Dataset (예상 5-7시간)
- [ ] Amazon 전처리
- [ ] Amazon 실험

### Phase 6: 최적화 (예상 4-6시간)
- [ ] 코드 최적화
- [ ] 문서화

**총 예상 시간**: 37-49시간

---

## 🚀 Quick Reference

### 현재 상태 확인
```bash
# 최근 worklog 확인
ls -lt worklog/ | head -1

# 다음 작업 확인
cat nextwork/$(ls -t nextwork/ | head -1)

# 현재 Phase TDD 확인
cat tdd/phase1_environment.md
```

### 작업 완료 시
```bash
# 1. Git commit
git add .
git commit -m "[Phase1] Task completed - $(date +'%Y-%m-%d %H:%M')"

# 2. Worklog 생성
touch worklog/$(date +'%Y%m%d_%H%M').md

# 3. Nextwork 생성
touch nextwork/$(date +'%Y%m%d_%H%M').md
```

---

## 💡 Tips

### 효율적인 작업
1. **한 번에 하나씩**: 한 task에 집중
2. **자주 commit**: 의미있는 단위로 commit
3. **문서화 우선**: 코드 작성 전 주석/docstring 작성
4. **테스트 습관화**: 작은 단위로 테스트

### Claude에게 요청할 때
- "현재 TDD phase1의 다음 task를 구현해줘"
- "worklog를 작성해줘"
- "다음 작업 계획(nextwork)을 작성해줘"
- "이 코드를 테스트하는 코드를 작성해줘"

---

## 🔗 External Resources

### 필수 논문
- **PARE** (CIKM 2023): 인기도 기반 추천
- **DeepAR** (Amazon 2019): 시계열 예측
- **SASRec** (ICDM 2018): Sequential 추천

### 참고 코드
- PARE-main: `/home/pkw_ime25/trendrec/PARE-main/PARE-main/code/`
- RecBole: https://github.com/RUCAIBox/RecBole
- GluonTS (DeepAR): https://github.com/awslabs/gluonts

### 데이터셋
- Douban: `/home/pkw_ime25/trendrec/douban_dataset/`
- Amazon: 추후 다운로드

---

**마지막 업데이트**: 2025-11-05
**작성자**: Claude Code
**버전**: 1.0
