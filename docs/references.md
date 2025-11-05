# 참고 논문 및 자료

## 핵심 논문

### 1. PARE (2023)
**제목**: Capturing Popularity Trends: A Simplistic Non-Personalized Approach for Enhanced Item Recommendation

**컨퍼런스**: CIKM 2023

**핵심 아이디어**:
- 비개인화 추천: 사용자 프라이버시 보호
- 아이템 인기도의 시간적 변화 모델링
- 4가지 모듈: popularity history, temporal impact, periodic impact, side information
- Attention layer로 모듈 융합

**우리 프로젝트와의 차이점**:
- PARE: 완전히 비개인화
- 우리: 개인화 + 인기도 결합 (α로 균형)

**참고할 점**:
- EMA를 통한 인기도 평활화
- 시간 임팩트 모델링
- Baseline과의 통합 방법

**파일 위치**: [PARE/](../PARE/), [paper/PARE.pdf](../paper/PARE.pdf)

---

## 관련 기법 논문

### 2. DeepAR (Amazon, 2019)
**제목**: DeepAR: Probabilistic Forecasting with Autoregressive Recurrent Networks

**학회**: International Journal of Forecasting

**핵심 기법**:
- RNN 기반 시계열 예측
- Autoregressive 방식으로 다중 시점 예측
- Covariates 통합 (시간, 메타데이터 등)
- 확률적 예측 (분포 출력)

**우리 적용**:
- 아이템 인기도 시계열 예측
- 4가지 입력 통합 (index, season, LLM emb, popularity history)
- 다중 시점 미래 인기도 예측

**참고 자료**:
- 논문: https://arxiv.org/abs/1704.04110
- 구현: GluonTS 라이브러리

---

### 3. SASRec (2018)
**제목**: Self-Attentive Sequential Recommendation

**컨퍼런스**: ICDM 2018

**핵심 기법**:
- Self-attention으로 사용자 시퀀스 모델링
- 순서 정보 보존 (positional encoding)
- 단방향 attention (autoregressive)

**우리 적용**:
- Baseline 모델로 사용 가능
- 또는 Trendness Model의 Transformer 구조 참고

**참고 자료**:
- 논문: https://arxiv.org/abs/1808.09781
- 코드: https://github.com/kang205/SASRec

---

### 4. BERT4Rec (2019)
**제목**: BERT4Rec: Sequential Recommendation with Bidirectional Encoder Representations from Transformer

**컨퍼런스**: CIKM 2019

**핵심 기법**:
- Bidirectional Transformer (BERT 스타일)
- Masked item prediction (Cloze task)
- 양방향 문맥 활용

**우리 적용**:
- Baseline 모델 대안
- 더 강력한 성능 기대

**참고 자료**:
- 논문: https://arxiv.org/abs/1904.06690

---

## 추천 시스템 기초

### 5. Collaborative Filtering
**대표 논문**: Matrix Factorization Techniques for Recommender Systems (2009)

**핵심 기법**:
- User-Item 상호작용 행렬 분해
- Latent factor 학습

**우리와의 관계**:
- 비시계열 baseline으로 성능 비교 가능

---

### 6. Time-aware Recommendation
**대표 논문**: Time-aware Recommender Systems (RecSys Tutorial 2015)

**핵심 개념**:
- Temporal dynamics in user preference
- Session-based recommendation
- Recency bias

**우리 적용**:
- 시간에 따른 인기도 변화 모델링
- 사용자 선호도의 시간적 변화 고려

---

## 데이터셋 관련

### 7. Douban Movie Dataset
**출처**: 중국 영화 리뷰 플랫폼

**특징**:
- 사용자-영화 interaction
- 리뷰 텍스트
- 시간 정보 포함

**전처리 참고**:
- [douban_dataset/](../douban_dataset/)

---

### 8. Amazon Product Dataset
**출처**: http://jmcauley.ucsd.edu/data/amazon/index_2014.html

**논문**: Image-based Recommendations on Styles and Substitutes (SIGIR 2015)

**특징**:
- 다양한 카테고리 (Home & Kitchen, Video Games 등)
- 리뷰, 평점, 메타데이터
- 대규모 (수백만 interaction)

**우리 계획**:
- Phase 5에서 추가 실험
- 도메인 간 일반화 성능 검증

---

## 구현 참고 자료

### PyTorch 공식 튜토리얼
- Transformer: https://pytorch.org/tutorials/beginner/transformer_tutorial.html
- RNN: https://pytorch.org/tutorials/intermediate/seq2seq_translation_tutorial.html
- Custom Dataset: https://pytorch.org/tutorials/beginner/basics/data_tutorial.html

### Hugging Face Transformers
- Positional Encoding 구현
- Attention 메커니즘
- https://huggingface.co/docs/transformers

### RecBole (추천 시스템 라이브러리)
- 다양한 baseline 모델 구현
- 평가 메트릭
- https://github.com/RUCAIBox/RecBole

---

## 평가 메트릭 참고

### 9. Ranking Metrics
**참고 논문**: The Use of MMR, Diversity-Based Reranking for Reordering Documents (1998)

**메트릭**:
- Hit Rate@K
- NDCG@K (Normalized Discounted Cumulative Gain)
- MRR (Mean Reciprocal Rank)
- Precision@K, Recall@K

### 10. Time Series Forecasting Metrics
- MAE (Mean Absolute Error)
- RMSE (Root Mean Squared Error)
- MAPE (Mean Absolute Percentage Error)
- Correlation (Pearson, Spearman)

---

## 추가 읽을거리

### 인기도 기반 추천
1. **RecPop**: Recommending based on Popularity
2. **Temporal Collaborative Filtering**: Modeling item dynamics in collaborative filtering (WSDM 2013)

### 하이브리드 추천
3. **Hybrid Recommender Systems**: Survey and Experiments (User Modeling 2002)
4. **Neural Collaborative Filtering** (WWW 2017): 개인화와 인기도 결합 아이디어

### Attention 메커니즘
5. **Attention is All You Need** (NeurIPS 2017): Transformer 원본 논문
6. **Self-Attention with Relative Position Representations** (NAACL 2018)

---

## 논문 읽기 우선순위

### 필수 (구현 전에 읽기)
1. ✅ PARE (CIKM 2023) - 이미 확인
2. DeepAR (Amazon 2019) - 시계열 예측 핵심
3. SASRec (ICDM 2018) - Baseline 모델

### 권장 (구현 중 참고)
4. BERT4Rec (CIKM 2019) - Transformer 구조 참고
5. Attention is All You Need (NeurIPS 2017) - Attention 메커니즘

### 선택 (실험 후 비교)
6. Temporal Collaborative Filtering - 시간 모델링
7. Neural Collaborative Filtering - 하이브리드 접근

---

## 코드 저장소

### 우리 참고 코드
- **PARE-main**: [PARE-main/PARE-main/code/](../PARE-main/PARE-main/code/)
  - `main.py`: 전체 학습 파이프라인
  - `Model.py`: PARE 모델 구현
  - `integrate.py`: Baseline과 통합

### 외부 저장소
- **SASRec**: https://github.com/kang205/SASRec
- **BERT4Rec**: https://github.com/FeiSun/BERT4Rec
- **RecBole**: https://github.com/RUCAIBox/RecBole
- **GluonTS** (DeepAR): https://github.com/awslabs/gluonts
