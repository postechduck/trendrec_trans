# Phase 1: 환경 설정 및 데이터 전처리

## 개요
- **목표**: 개발 환경 구축 및 Douban Dataset 전처리 완료
- **예상 시간**: 3-4시간
- **의존성**: 없음 (시작 단계)
- **완료 조건**: 전처리된 데이터 파일 생성 및 로드 가능

---

## Tasks

### Step 1.1: 개발 환경 구축
**예상 시간**: 30분

#### Subtasks
- [ ] Python 가상환경 생성
  ```bash
  python -m venv venv
  source venv/bin/activate  # Linux/Mac
  ```
- [ ] requirements.txt 작성
- [ ] 필수 라이브러리 설치
  - PyTorch
  - NumPy, Pandas
  - scikit-learn
  - matplotlib, seaborn
  - PyYAML (config 파일용)
- [ ] GPU 환경 확인
  ```python
  import torch
  print(torch.cuda.is_available())
  ```
- [ ] 디렉토리 구조 생성
  ```bash
  mkdir -p main/{data,models,train,evaluation,utils}
  mkdir -p configs data/{raw,processed} checkpoints results logs
  ```

**체크 포인트**:
- [ ] `pip list` 실행 시 필요한 패키지 확인
- [ ] `import torch` 성공
- [ ] 디렉토리 구조 생성 완료

**참고 자료**:
- `docs/project_structure.md`

---

### Step 1.2: Dataset - 확장 가능한 구조 구현
**예상 시간**: 1.5시간

**⚠️ 중요**: 확장 가능한 설계로 다양한 데이터셋 지원

#### Subtasks
- [ ] **Abstract Base Class 작성** (`main/data/base_dataset.py`)
  ```python
  from abc import ABC, abstractmethod
  from typing import Tuple, Dict

  class BaseRecommendationDataset(ABC):
      """
      Base class for all recommendation datasets

      ⚠️ 확장성: 새로운 데이터셋은 이 클래스를 상속
      """
      def __init__(self, config):
          self.config = config
          self.data = None

      @abstractmethod
      def load_raw_data(self) -> Tuple:
          """Load raw data files"""
          pass

      @abstractmethod
      def preprocess(self):
          """Preprocess and clean data"""
          pass

      @abstractmethod
      def get_statistics(self) -> Dict:
          """Return dataset statistics"""
          pass

      def get_name(self) -> str:
          """Return dataset name"""
          return self.__class__.__name__
  ```

- [ ] **Douban Dataset 구현** (기본, `main/data/douban_dataset.py`)
  ```python
  from .base_dataset import BaseRecommendationDataset

  class DoubanDataset(BaseRecommendationDataset):
      """Douban Movie Dataset (기본)"""

      def load_raw_data(self):
          """Load Douban movie reviews, movies, users"""
          # Review data: user_id, item_id, rating, timestamp
          reviews = self._load_reviews()
          movies = self._load_movies()
          users = self._load_users()
          return reviews, movies, users

      def _load_reviews(self):
          # moviereviews_cleaned.txt 로드
          pass

      def _load_movies(self):
          # movies_cleaned.txt 로드
          pass

      def _load_users(self):
          # users_cleaned.txt 로드
          pass

      def preprocess(self):
          # Douban specific preprocessing
          pass

      def get_statistics(self):
          return {
              'num_users': len(self.users),
              'num_items': len(self.items),
              'num_interactions': len(self.interactions),
              'sparsity': self._calc_sparsity(),
              'time_range': (self.min_time, self.max_time)
          }
  ```

- [ ] **Dataset Factory 작성** (`main/data/dataset_factory.py`)
  ```python
  def create_dataset(dataset_name: str, config):
      """
      Factory function to create datasets

      Args:
          dataset_name: 'douban', 'amazon', 'yelp', 등
          config: Dataset configuration

      Returns:
          BaseRecommendationDataset instance

      ⚠️ 확장성: 새 데이터셋 추가 시 여기에 등록
      """
      datasets = {
          'douban': DoubanDataset,
          # 'amazon': AmazonDataset,  # 향후 추가
          # 'yelp': YelpDataset,      # 향후 추가
      }

      if dataset_name not in datasets:
          raise ValueError(f"Unknown dataset: {dataset_name}")

      return datasets[dataset_name](config)
  ```

- [ ] 데이터 통계 분석
  - 사용자 수
  - 아이템 수
  - Interaction 수
  - 시간 범위 (earliest ~ latest timestamp)
  - Sparsity 계산
- [ ] 탐색적 데이터 분석 노트북 작성 (`notebooks/data_exploration.ipynb`)

**체크 포인트**:
- [ ] BaseRecommendationDataset 작성 완료
- [ ] DoubanDataset 구현 완료
- [ ] Dataset Factory 작성 완료
- [ ] 데이터 로드 성공
- [ ] 데이터 통계 확인
- [ ] 확장성 테스트 통과

**확장 가능성**:
- [ ] 새 데이터셋 추가 시 `BaseRecommendationDataset` 상속
- [ ] Config 파일로 데이터셋 선택
  ```yaml
  data:
    dataset: "douban"  # 또는 "amazon", "yelp"
  ```

**참고 자료**:
- `PARE-main/PARE-main/code/data_set.py`
- `claude.md` - 확장성 설계 원칙

---

### Step 1.3: 시계열 데이터 구축
**예상 시간**: 1시간

#### Subtasks
- [ ] Timestamp 기준 정렬
- [ ] Train/Valid/Test 분할 함수 작성 (`main/data/preprocessor.py`)
  ```python
  def temporal_split(data, train_ratio=0.7, valid_ratio=0.1):
      # 시간 순서 유지하며 분할
      # Returns: train_data, valid_data, test_data
      pass
  ```
- [ ] 시간 윈도우 설정
  - 인기도 계산 윈도우 (예: 7일)
  - History 길이 (예: 50개 interaction)
- [ ] User sequence 생성
  ```python
  def create_user_sequences(data, seq_len=50):
      # Returns: {user_id: [item_seq, timestamp_seq]}
      pass
  ```

**체크 포인트**:
- [ ] Train/Valid/Test 데이터 생성 성공
- [ ] 시간 순서 보존 확인
- [ ] User sequence 생성 확인

**참고 자료**:
- `docs/technical_implementation.md` - Section 5

---

### Step 1.4: 인기도 계산 및 시계열 구축
**예상 시간**: 1-1.5시간

#### Subtasks
- [ ] 인기도 계산 함수 작성 (`main/data/popularity_calculator.py`)
  ```python
  def calculate_popularity(data, time_window=7):
      """
      Args:
          data: interaction data with timestamps
          time_window: days for popularity calculation
      Returns:
          popularity_timeseries: {item_id: {timestamp: popularity}}
      """
      pass
  ```
- [ ] 시간 윈도우별 interaction 횟수 집계
- [ ] 정규화 (Min-Max or Z-score)
  ```python
  def normalize_popularity(popularity_dict, method='minmax'):
      pass
  ```
- [ ] 인기도 시계열 데이터 저장
  - Format: `{item_id: [(timestamp, popularity), ...]}`
- [ ] 인기도 분포 시각화

**체크 포인트**:
- [ ] 모든 아이템의 인기도 계산 완료
- [ ] 정규화 확인 (0~1 범위)
- [ ] 시계열 데이터 저장 성공

**참고 자료**:
- `plan/02_architecture_details.md` - EMA/DeepAR 입력

---

### Step 1.5: 아이템 메타데이터 전처리
**예상 시간**: 30-45분

#### Subtasks
- [ ] Title, Category 추출
- [ ] LLM 임베딩 생성 (사전 학습 모델 사용)
  ```python
  from transformers import AutoTokenizer, AutoModel

  def generate_item_embeddings(item_texts, model_name='bert-base-chinese'):
      # Returns: {item_id: embedding_vector}
      pass
  ```
- [ ] 임베딩 저장
  - Format: `{item_id: np.array([768])}`
- [ ] Season embedding 생성
  ```python
  def get_season_from_timestamp(timestamp):
      # Returns: month (1-12)
      pass
  ```

**체크 포인트**:
- [ ] 모든 아이템 임베딩 생성 완료
- [ ] 임베딩 shape 확인 (768차원 등)
- [ ] 저장 파일 생성 확인

**참고 자료**:
- `plan/02_architecture_details.md` - DeepAR Covariates
- Hugging Face Transformers 문서

---

### Step 1.6: 데이터 저장 및 검증
**예상 시간**: 30분

#### Subtasks
- [ ] 전처리 데이터 저장
  ```
  data/processed/douban/
  ├── train.pkl
  ├── valid.pkl
  ├── test.pkl
  ├── popularity_timeseries.pkl
  ├── item_embeddings.pkl
  └── item_metadata.pkl
  ```
- [ ] 데이터 로드 테스트
  ```python
  def test_load_processed_data():
      train = load_pickle('data/processed/douban/train.pkl')
      assert len(train) > 0
      # ...
  ```
- [ ] 데이터 integrity 체크
  - User ID 일관성
  - Item ID 일관성
  - Timestamp 순서
- [ ] README 작성 (`data/processed/douban/README.md`)

**체크 포인트**:
- [ ] 모든 파일 저장 완료
- [ ] 파일 크기 합리적인지 확인
- [ ] 로드 테스트 성공

---

## 완료 조건 체크리스트

### 필수 조건
- [ ] 모든 Step 1.1 ~ 1.6 완료
- [ ] 전처리 데이터 파일 6개 생성
- [ ] 데이터 로드 및 검증 성공
- [ ] `main/data/` 모듈 작성 완료
  - `data_loader.py`
  - `preprocessor.py`
  - `popularity_calculator.py`

### 문서화
- [ ] 코드 주석 작성
- [ ] Docstring 추가
- [ ] `notebooks/data_exploration.ipynb` 작성

### Git
- [ ] 각 Step 완료 시 commit
- [ ] 최종 commit: `[Phase1] Complete data preprocessing - {시간}`

### 로그
- [ ] worklog 작성 (`worklog/YYYYMMDD_HHMM.md`)
- [ ] nextwork 작성 (`nextwork/YYYYMMDD_HHMM.md`)

---

## 다음 Phase 준비

### Phase 2 사전 준비
- [ ] EMA 수식 이해
- [ ] DeepAR 논문 읽기 (간략히)
- [ ] Baseline 모델 선택 (SASRec 추천)

### 확인 사항
- [ ] GPU 메모리 충분한지 확인
- [ ] 데이터 로드 속도 acceptable한지 확인
- [ ] Batch size 결정 (예: 128)

---

## Troubleshooting

### 데이터 로드 실패
- 파일 경로 확인
- 인코딩 문제 (UTF-8)
- 파일 포맷 확인

### 메모리 부족
- 배치로 나눠서 처리
- Generator 사용
- 불필요한 데이터 삭제

### 시간이 너무 오래 걸림
- 샘플 데이터로 먼저 테스트
- 병렬 처리 고려
- 캐싱 활용

---

**Phase 1 시작일**: {작성 시 입력}
**Phase 1 완료일**: {완료 시 입력}
**실제 소요 시간**: {완료 시 입력}
