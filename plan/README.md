# 프로젝트 계획 (Project Plan)

## 📚 plan 폴더 개요

이 폴더는 **전략적 계획 및 아키텍처 설계**를 담고 있습니다.
기술적 구현 세부사항은 [../docs/](../docs/) 폴더를 참고하세요.

---

## 문서 목록

### 1. [프로젝트 개요](01_project_overview.md)
- 프로젝트 핵심 아이디어
- 주요 컴포넌트 소개
- 수식 정리
- 데이터셋 정보

### 2. [아키텍처 설계](02_architecture_details.md)
- 전체 시스템 구조
- 모듈별 상세 설계
  - DeepAR Module
  - EMA Module
  - Trendness Model
  - Baseline Model
  - Integration Module
- 데이터 플로우

### 3. [구현 단계별 계획](03_implementation_steps.md)
- Phase 1: 환경 설정 및 데이터 전처리
- Phase 2: 기본 모듈 구현
- Phase 3: 핵심 모듈 구현
- Phase 4: 학습 및 평가
- Phase 5: Amazon Dataset 확장
- Phase 6: 최적화 및 문서화
- 예상 소요 시간 및 마일스톤

---

## 📊 프로젝트 요약

### 목표
미래의 사용자-아이템 interaction을 예측하여 추천 시스템의 성능을 향상시키는 프레임워크 개발

### 핵심 기술
- **DeepAR**: 시계열 인기도 예측
- **Trendness Model**: 사용자의 인기도 선호 학습 (α)
- **Integration**: 개인화 추천과 인기도 기반 추천의 균형

### 최종 예측 수식
```
y_new(u, i, T) = (1 - α) * y_baseline + α * p_popularity

여기서:
- y_baseline: 개인화 추천 점수
- p_popularity: 예측된 미래 인기도 (DeepAR + EMA)
- α: 사용자 선호도 가중치 (Trendness Model)
```

---

## 🎯 마일스톤

| 마일스톤 | 목표 | 예상 기간 |
|---------|------|----------|
| M1: 핵심 프로토타입 | Phase 1-2 + Phase 3.1 완료 | 1주 |
| M2: Douban 실험 | Phase 3.2 + Phase 4 완료 | 2-3주 |
| M3: 확장 및 마무리 | Phase 5-6 완료 | 4주 |

---

## 📝 Phase별 체크리스트

### Phase 1: 환경 설정 및 데이터 전처리
- [ ] Python 환경 구축
- [ ] Douban Dataset 전처리
- [ ] 인기도 계산 및 시계열 구축

### Phase 2: 기본 모듈 구현
- [ ] EMA Module
- [ ] DeepAR Module
- [ ] Baseline Model 적용

### Phase 3: 핵심 모듈 구현
- [ ] Trendness Model
- [ ] Integration Module

### Phase 4: 학습 및 평가
- [ ] 학습 파이프라인 구축
- [ ] 평가 메트릭 구현
- [ ] Douban 실험 및 분석

### Phase 5: Amazon Dataset 확장
- [ ] Amazon 전처리
- [ ] Amazon 실험

### Phase 6: 최적화 및 문서화
- [ ] 코드 최적화
- [ ] 문서 작성

---

## 📁 프로젝트 구조

```
trendrec/
├── plan/              ← 현재 위치 (전략 및 아키텍처)
│   ├── README.md
│   ├── 01_project_overview.md
│   ├── 02_architecture_details.md
│   └── 03_implementation_steps.md
│
├── docs/              ← 기술 문서 (구현 세부사항)
│   ├── technical_implementation.md
│   ├── project_structure.md
│   └── references.md
│
├── framework/         ← Framework 설명 이미지
├── PARE/              ← PARE 논문 이미지
├── PARE-main/         ← PARE 원본 코드
└── douban_dataset/    ← Douban 데이터
```

---

## 🔗 관련 문서

### 기술 구현 세부사항 → [docs/technical_implementation.md](../docs/technical_implementation.md)
- DeepAR 구현 코드 예시
- EMA 구현
- Trendness Model 구현
- 통합 모델 및 학습 전략
- 데이터 로딩 최적화
- 평가 메트릭 구현
- 하이퍼파라미터 추천
- 디버깅 팁

### 프로젝트 구조 → [docs/project_structure.md](../docs/project_structure.md)
- 권장 디렉토리 구조
- 핵심 파일 설명
- 데이터 파일 명명 규칙
- Git 관리 방법

### 참고 자료 → [docs/references.md](../docs/references.md)
- PARE 논문 분석
- 관련 기법 논문 (DeepAR, SASRec, BERT4Rec 등)
- 데이터셋 정보
- 외부 코드 저장소

---

## 🚀 빠른 시작

### 1단계: 계획 이해하기
```bash
cd /home/pkw_ime25/trendrec/plan

# 순서대로 읽기
cat 01_project_overview.md      # 전체 개요
cat 02_architecture_details.md  # 아키텍처
cat 03_implementation_steps.md  # 단계별 계획
```

### 2단계: 기술 문서 확인
```bash
cd /home/pkw_ime25/trendrec/docs

# 구현 가이드 확인
cat technical_implementation.md  # 코드 예시 및 구현 방법
cat project_structure.md         # 프로젝트 구조
cat references.md                # 참고 논문
```

### 3단계: 구현 시작
- [03_implementation_steps.md](03_implementation_steps.md)의 Phase 1부터 시작
- 체크리스트를 따라 단계별 진행

---

## 💡 참고사항

- **계획 수정**: 프로젝트 진행 중 계획이 변경되면 이 문서들을 업데이트하세요
- **Git 관리**: 각 Phase 완료 시 commit 권장
- **실험 로그**: 결과를 `results/` 폴더에 저장

---

**작성일**: 2025-11-04
**버전**: 1.1
**최종 수정**: plan/docs 폴더 분리 완료
