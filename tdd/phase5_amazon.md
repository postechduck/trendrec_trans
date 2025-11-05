# Phase 5: Amazon Dataset 확장

## 개요
- **목표**: Amazon Dataset 전처리 및 실험 수행
- **예상 시간**: 5-7시간
- **의존성**: Phase 4 완료 (Douban 실험 성공)
- **완료 조건**: Amazon 데이터 학습 완료 및 Douban과 비교 분석

---

## Tasks

### Step 5.1: Amazon Dataset 다운로드
**예상 시간**: 30분

#### Subtasks
- [ ] Amazon Dataset 선택
  - 추천: Home & Kitchen 또는 Video Games
  - 링크: http://jmcauley.ucsd.edu/data/amazon/index_2014.html
- [ ] 데이터 다운로드
  ```bash
  wget http://snap.stanford.edu/data/amazon/productGraph/categoryFiles/reviews_Video_Games_5.json.gz
  wget http://snap.stanford.edu/data/amazon/productGraph/categoryFiles/meta_Video_Games.json.gz
  ```
- [ ] 압축 해제
- [ ] 데이터 위치 확인
  ```
  data/raw/amazon/
  ├── reviews_Video_Games_5.json
  └── meta_Video_Games.json
  ```

**체크 포인트**:
- [ ] 파일 다운로드 완료
- [ ] 파일 크기 확인
- [ ] JSON 형식 확인

**참고 자료**:
- `docs/references.md` - Section 8

---

### Step 5.2: Amazon 데이터 전처리
**예상 시간**: 2-3시간

#### Subtasks
- [ ] Amazon 데이터 로더 작성 (`main/data/amazon_loader.py`)
  ```python
  def load_amazon_reviews(path):
      """
      Load Amazon review data
      Format: reviewerID, asin (item_id), overall (rating), unixReviewTime
      """
      reviews = []
      with open(path) as f:
          for line in f:
              review = json.loads(line)
              reviews.append({
                  'user_id': review['reviewerID'],
                  'item_id': review['asin'],
                  'rating': review['overall'],
                  'timestamp': review['unixReviewTime']
              })
      return pd.DataFrame(reviews)

  def load_amazon_metadata(path):
      """
      Load Amazon item metadata
      Format: asin, title, categories, brand
      """
      pass
  ```
- [ ] Douban과 동일한 전처리 파이프라인 적용
  - Timestamp 정렬
  - Train/Valid/Test 분할
  - 인기도 계산
  - 시계열 구축
- [ ] User sequence 생성
- [ ] 아이템 임베딩 생성 (영어 BERT)
  - `bert-base-uncased` 또는 `distilbert-base-uncased`
- [ ] 데이터 저장
  ```
  data/processed/amazon/
  ├── train.pkl
  ├── valid.pkl
  ├── test.pkl
  ├── popularity_timeseries.pkl
  ├── item_embeddings.pkl
  └── item_metadata.pkl
  ```

**체크 포인트**:
- [ ] 전처리 파이프라인 실행 성공
- [ ] 모든 파일 생성 확인
- [ ] 데이터 통계 확인

**참고 자료**:
- Phase 1 전처리 코드 재사용
- Amazon 데이터셋 문서

---

### Step 5.3: 도메인 특성 분석
**예상 시간**: 1시간

#### Subtasks
- [ ] Amazon vs Douban 비교 분석
  - 사용자 수
  - 아이템 수
  - Interaction 수
  - Sparsity
  - 시간 범위
  - 인기도 분포
- [ ] 도메인 차이 분석
  - 영화 vs 제품
  - 리뷰 패턴
  - 인기도 변화 속도
- [ ] 분석 노트북 작성 (`notebooks/amazon_analysis.ipynb`)

**체크 포인트**:
- [ ] 통계 비교 완료
- [ ] 도메인 차이 문서화

---

### Step 5.4: Config 설정 및 조정
**예상 시간**: 30분

#### Subtasks
- [ ] Amazon용 config 작성 (`configs/train_config_amazon.yaml`)
  ```yaml
  data:
    dataset: "amazon"
    category: "video_games"
    seq_len: 50
    time_window: 7

  model:
    hidden_size: 128  # Douban과 동일하게 시작
    # ...

  training:
    strategy: "stable_freeze"
    # ...
  ```
- [ ] 하이퍼파라미터 조정 (필요 시)
  - Learning rate
  - Batch size
  - Hidden size

**체크 포인트**:
- [ ] Config 파일 작성 완료
- [ ] 차이점 문서화

---

### Step 5.5: Amazon Dataset 학습
**예상 시간**: 실행 시간 (대기)

#### Subtasks
- [ ] Strategy A로 Amazon 학습 실행
  ```bash
  python main/train/train.py --config configs/train_config_amazon.yaml --strategy stable_freeze
  ```
- [ ] 학습 모니터링
  - Loss 추이
  - Early stopping 시점
  - α 분포
- [ ] 체크포인트 저장 확인
- [ ] 로그 수집

**체크 포인트**:
- [ ] 학습 완료
- [ ] 체크포인트 저장
- [ ] 로그 저장

---

### Step 5.6: Amazon Dataset 평가
**예상 시간**: 1-2시간

#### Subtasks
- [ ] Test 데이터 평가
  ```bash
  python main/evaluation/evaluate.py --checkpoint checkpoints/amazon/strategy_a_final.pth
  ```
- [ ] 결과 저장 (`results/amazon/strategy_a_results.json`)
- [ ] 메트릭 계산
  - Hit Rate@K
  - NDCG@K
  - 인기도 예측 MAE
  - α 분포
- [ ] 결과 분석

**체크 포인트**:
- [ ] 평가 완료
- [ ] 결과 저장
- [ ] 메트릭 수집

---

### Step 5.7: Douban vs Amazon 비교 분석
**예상 시간**: 1-2시간

#### Subtasks
- [ ] 성능 비교
  ```python
  # Comparison table
  |        | Douban | Amazon |
  |--------|--------|--------|
  | HR@10  | X.XX   | Y.YY   |
  | NDCG@10| X.XX   | Y.YY   |
  | MAE    | X.XX   | Y.YY   |
  ```
- [ ] α 분포 비교
  - Douban: 영화 도메인
  - Amazon: 제품 도메인
  - 사용자 인기도 선호 차이
- [ ] 도메인 간 일반화 분석
- [ ] 시각화 (`notebooks/domain_comparison.ipynb`)
  - 메트릭 비교 차트
  - α 분포 비교
  - 인기도 예측 정확도 비교
- [ ] 결과 문서 작성 (`results/domain_comparison_report.md`)

**체크 포인트**:
- [ ] 비교 분석 완료
- [ ] 시각화 완료
- [ ] 문서 작성 완료

---

### Step 5.8: (선택) 도메인 간 전이 학습
**예상 시간**: 2-3시간 (선택적)

#### Subtasks
- [ ] Douban에서 학습한 모델을 Amazon에 Fine-tuning
- [ ] Transfer learning 실험
  - Douban 체크포인트 로드
  - Amazon 데이터로 Fine-tuning
- [ ] 결과 비교
  - From scratch vs Transfer learning

**체크 포인트**:
- [ ] Transfer learning 실험 완료
- [ ] 결과 비교 완료

---

## 완료 조건 체크리스트

### 필수 조건
- [ ] 모든 Step 5.1 ~ 5.7 완료
- [ ] Amazon 데이터 전처리 완료
- [ ] Amazon 학습 및 평가 완료
- [ ] Douban vs Amazon 비교 완료

### 파일 생성
- [ ] `data/processed/amazon/` 파일들
- [ ] `configs/train_config_amazon.yaml`
- [ ] `main/data/amazon_loader.py`
- [ ] `checkpoints/amazon/strategy_a_final.pth`
- [ ] `results/amazon/strategy_a_results.json`
- [ ] `results/domain_comparison_report.md`

### 문서화
- [ ] Amazon 실험 결과 문서
- [ ] 도메인 비교 분석 노트북
- [ ] Transfer learning 결과 (선택)

### Git
- [ ] 각 Step 완료 시 commit
- [ ] 최종 commit: `[Phase5] Complete Amazon dataset experiments - {시간}`

### 로그
- [ ] worklog 작성
- [ ] nextwork 작성 (Phase 6 준비)

---

## 다음 Phase 준비

### Phase 6: 최적화 및 문서화
- 코드 리팩토링 계획
- 성능 프로파일링 준비
- 문서 구조 계획

---

## Troubleshooting

### 데이터 로드 실패
- JSON 형식 확인
- 인코딩 문제
- 파일 경로 확인

### 메모리 부족
- 샘플링하여 데이터 크기 줄이기
- 배치 크기 감소
- Gradient accumulation

### 성능이 Douban보다 낮음
- 하이퍼파라미터 조정
- 도메인 특성 고려
- 더 많은 epoch 학습

---

**Phase 5 시작일**: {작성 시 입력}
**Phase 5 완료일**: {완료 시 입력}
**실제 소요 시간**: {완료 시 입력}
