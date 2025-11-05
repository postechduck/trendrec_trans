# 미래 Interaction 예측 기반 추천 알고리즘 구현 계획

## 프로젝트 개요

### 핵심 아이디어
미래의 사용자-아이템 interaction을 예측하여 추천 시스템에 반영하는 프레임워크 구현

### 주요 컴포넌트
1. **DeepAR**: 시계열 아이템 인기도 **변화량** 예측 모듈
2. **EMA (Exponential Moving Average)**: 아이템 인기도 **평균치** 예측 모듈
3. **Popularity Fusion**: DeepAR 변화량 + EMA 평균치 → 최종 인기도 예측
4. **Baseline Model**: 개인화된 사용자 선호도 기반 추천
5. **Trendness Model**: 사용자의 인기도 선호 가중치(α) 학습
6. **Final Fusion**: Baseline과 Popularity를 α로 가중 결합

### 데이터셋
- **Primary**: Douban Movie Dataset (moviereviews, movies, users)
- **Secondary**: Amazon Dataset (추후 실험용)

### 참고 자료
- PARE 논문 (CIKM 2023): 인기도 기반 비개인화 추천
- PARE 코드베이스: [PARE-main/PARE-main/code/](../PARE-main/PARE-main/code/)
- Framework 다이어그램: [framework/](../framework/)

---

## 수식 정리

### 최종 예측 수식
```
y_new(u, i, T) = (1 - α) * y_u^i + α * p^(T,i)
```
- `y_u^i`: Baseline 모델의 사용자 u가 아이템 i를 선택할 점수
- `p^(T,i)`: T 시점 아이템 i의 예측 인기도
- `α`: 사용자 u가 인기있는 아이템을 선호하는 정도 (학습 파라미터)

### 인기도 예측 수식
```
p^(T,i) = EMA(popularity_history) + DeepAR(변화량)
```
- **EMA**: 과거 인기도의 지수 이동 평균 (평균치 예측)
- **DeepAR**: 시계열 기반 인기도 변화량 예측 (트렌드)
- **합**: EMA 평균 + DeepAR 변화량 = 최종 예측 인기도

### 학습 과정
1. **Stage 1**: DeepAR과 EMA를 인기도 예측 태스크로 학습
2. **Stage 2**: Trendness Model로 α(가중치) 학습
3. **Stage 3**: End-to-end Fine-tuning
