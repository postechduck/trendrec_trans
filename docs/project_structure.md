# 프로젝트 디렉토리 구조

## 권장 디렉토리 구조

```
trendrec/
├── README.md                      # 프로젝트 설명서
├── requirements.txt               # Python 패키지 목록
├── setup.py                       # 패키지 설치 스크립트
├── .gitignore                     # Git 제외 파일
│
├── configs/                       # 설정 파일
│   ├── train_config.yaml         # 학습 설정
│   ├── model_config.yaml         # 모델 하이퍼파라미터
│   └── data_config.yaml          # 데이터 설정
│
├── data/                          # 데이터 디렉토리
│   ├── raw/                      # 원본 데이터
│   │   ├── douban/
│   │   │   ├── moviereviews_cleaned.txt
│   │   │   ├── movies_cleaned.txt
│   │   │   └── users_cleaned.txt
│   │   └── amazon/
│   │       └── ...
│   │
│   └── processed/                # 전처리된 데이터
│       ├── douban/
│       │   ├── train.pkl
│       │   ├── valid.pkl
│       │   ├── test.pkl
│       │   └── popularity_timeseries.pkl
│       └── amazon/
│           └── ...
│
├── src/                           # 소스 코드
│   ├── __init__.py
│   │
│   ├── data/                     # 데이터 처리 모듈
│   │   ├── __init__.py
│   │   ├── data_loader.py        # 데이터 로더
│   │   ├── preprocessor.py       # 전처리
│   │   ├── popularity_calculator.py
│   │   └── dataset.py            # PyTorch Dataset
│   │
│   ├── models/                   # 모델 구현
│   │   ├── __init__.py
│   │   ├── ema.py                # EMA 모듈
│   │   ├── deepar.py             # DeepAR 모듈
│   │   ├── embeddings.py         # 임베딩 레이어
│   │   ├── transformer_encoder.py # Transformer
│   │   ├── trendness_model.py    # Trendness Model
│   │   ├── baseline.py           # Baseline 모델 인터페이스
│   │   ├── sasrec.py             # SASRec 구현 (선택)
│   │   └── integrated_model.py   # 통합 모델
│   │
│   ├── train/                    # 학습 관련
│   │   ├── __init__.py
│   │   ├── trainer.py            # 학습 클래스
│   │   └── losses.py             # 손실 함수
│   │
│   ├── evaluation/               # 평가 관련
│   │   ├── __init__.py
│   │   ├── metrics.py            # 평가 메트릭
│   │   └── evaluator.py          # 평가 클래스
│   │
│   └── utils/                    # 유틸리티
│       ├── __init__.py
│       ├── logger.py             # 로깅
│       ├── checkpoint.py         # 체크포인트 관리
│       └── visualization.py      # 시각화
│
├── experiments/                   # 실험 스크립트
│   ├── douban_experiment.py      # Douban 실험
│   ├── amazon_experiment.py      # Amazon 실험
│   └── ablation_study.py         # Ablation Study
│
├── notebooks/                     # Jupyter Notebooks
│   ├── data_exploration.ipynb    # 데이터 탐색
│   ├── result_analysis.ipynb     # 결과 분석
│   └── visualization.ipynb       # 시각화
│
├── tests/                         # 단위 테스트
│   ├── __init__.py
│   ├── test_ema.py
│   ├── test_deepar.py
│   ├── test_trendness_model.py
│   └── test_integration.py
│
├── scripts/                       # 실행 스크립트
│   ├── train.sh                  # 학습 실행
│   ├── evaluate.sh               # 평가 실행
│   └── preprocess_data.sh        # 데이터 전처리
│
├── checkpoints/                   # 모델 체크포인트
│   ├── douban/
│   │   ├── best_model.pth
│   │   └── last_model.pth
│   └── amazon/
│       └── ...
│
├── results/                       # 실험 결과
│   ├── douban/
│   │   ├── metrics.json
│   │   ├── predictions.pkl
│   │   └── figures/
│   └── amazon/
│       └── ...
│
├── logs/                          # 로그 파일
│   ├── train.log
│   └── tensorboard/
│
├── docs/                          # 문서
│   ├── api_reference.md
│   ├── experiment_results.md
│   └── architecture.md
│
├── PARE/                          # 참고 자료 (기존)
│   └── PARE_page*.png
│
├── framework/                     # Framework 설명 (기존)
│   └── framework_fig*.png
│
├── PARE-main/                     # PARE 원본 코드 (기존)
│   └── PARE-main/
│
├── douban_dataset/                # Douban 데이터 (기존)
│   └── ...
│
└── plan/                          # 구현 계획 (현재 작업)
    ├── 01_project_overview.md
    ├── 02_architecture_details.md
    ├── 03_implementation_steps.md
    └── 04_directory_structure.md
```

---

## 핵심 파일 설명

### 설정 파일
- **configs/train_config.yaml**: 학습률, 배치 크기, 에폭 수 등
- **configs/model_config.yaml**: 모델 하이퍼파라미터 (hidden size, layers 등)
- **configs/data_config.yaml**: 데이터 경로, 시간 윈도우 설정 등

### 데이터 모듈
- **src/data/data_loader.py**: Douban/Amazon 데이터 로드 함수
- **src/data/preprocessor.py**: 시계열 분할, 정규화 등
- **src/data/dataset.py**: PyTorch Dataset 클래스 (배치 생성)

### 모델 모듈
- **src/models/integrated_model.py**: 전체 프레임워크 통합 클래스
  ```python
  class IntegratedModel(nn.Module):
      def __init__(self):
          self.deepar = DeepAR()
          self.ema = EMA()
          self.trendness = TrendnessModel()
          self.baseline = BaselineModel()

      def forward(self, user_seq, item_pop_history, ...):
          # 1. DeepAR + EMA
          p_trend = self.deepar(...)
          p_status = self.ema(...)
          p_popularity = p_trend + p_status

          # 2. Baseline
          y_baseline = self.baseline(user_seq)

          # 3. Trendness (α)
          alpha = self.trendness(user_seq, ...)

          # 4. Final fusion
          y_new = (1 - alpha) * y_baseline + alpha * p_popularity
          return y_new, alpha, p_popularity
  ```

### 학습 모듈
- **src/train/trainer.py**: 학습 루프, 검증, 체크포인트 저장
- **experiments/douban_experiment.py**: 전체 학습 파이프라인 실행

### 평가 모듈
- **src/evaluation/metrics.py**: Hit Rate, NDCG, MAE 등 계산
- **src/evaluation/evaluator.py**: 평가 실행 및 결과 저장

---

## 데이터 파일 명명 규칙

### 전처리된 데이터
```
data/processed/douban/
├── train.pkl              # 학습 데이터
├── valid.pkl              # 검증 데이터
├── test.pkl               # 테스트 데이터
├── popularity_timeseries.pkl  # 아이템별 인기도 시계열
├── item_metadata.pkl      # 아이템 메타데이터
└── user_metadata.pkl      # 사용자 메타데이터 (선택)
```

### 체크포인트
```
checkpoints/douban/
├── best_model_epoch10.pth     # 최고 성능 모델
├── last_model.pth             # 마지막 에폭 모델
└── stage1_deepar.pth          # Stage별 저장 (선택)
```

### 결과 파일
```
results/douban/
├── metrics.json               # 평가 메트릭 (JSON)
├── predictions.pkl            # 예측 결과
├── alpha_distribution.pkl     # α 값 분포
└── figures/
    ├── hit_rate_comparison.png
    ├── popularity_prediction.png
    └── case_study_user123.png
```

---

## Git 관리

### .gitignore 추가 항목
```
# Data
data/raw/
data/processed/
*.pkl
*.csv
*.txt

# Checkpoints
checkpoints/
*.pth
*.pt

# Logs
logs/
*.log
tensorboard/

# Results
results/

# Python
__pycache__/
*.pyc
.ipynb_checkpoints/

# Environment
.venv/
venv/
.conda/
```

### Git Workflow
1. 각 Phase마다 feature branch 생성
   ```bash
   git checkout -b feature/phase1-data-preprocessing
   ```
2. 작업 완료 후 main에 merge
3. 중요 마일스톤마다 태그 생성
   ```bash
   git tag -a v0.1-prototype -m "Phase 2 완료: 기본 모듈"
   ```
