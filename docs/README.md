# 기술 문서 (Technical Documentation)

## 📚 docs 폴더 개요

이 폴더는 **기술적 구현 세부사항 및 개발 가이드**를 담고 있습니다.
프로젝트 전략 및 계획은 [../plan/](../plan/) 폴더를 참고하세요.

---

## 문서 목록

### 1. [기술 구현 가이드](technical_implementation.md)
상세 코드 예시 및 구현 방법:
- DeepAR 구현 세부사항 (입력 처리, 다중 시점 예측)
- EMA 구현 (지수 이동 평균 계산)
- Trendness Model 구현 (Transformer Encoder, Positional Encoding)
- 통합 모델 및 다단계 학습 전략
- 데이터 로딩 최적화 (PyTorch Dataset, Batch Collation)
- 평가 메트릭 구현 (Hit Rate, NDCG, MAE, Correlation)
- 하이퍼파라미터 추천
- 디버깅 팁

### 2. [프로젝트 구조](project_structure.md)
디렉토리 및 파일 구조:
- 권장 디렉토리 구조 (src/, data/, experiments/ 등)
- 핵심 파일 설명 (models, train, evaluation 모듈)
- 데이터 파일 명명 규칙
- Git 관리 방법 (.gitignore, workflow)

### 3. [참고 자료](references.md)
논문 및 외부 리소스:
- PARE (CIKM 2023) 논문 분석
- 관련 기법 논문 (DeepAR, SASRec, BERT4Rec 등)
- 데이터셋 정보 (Douban, Amazon)
- 구현 참고 자료 (PyTorch 튜토리얼, Hugging Face)
- 외부 코드 저장소

---

## 🔗 전략 문서 링크

프로젝트 계획 및 아키텍처는 [../plan/](../plan/) 폴더:
- [프로젝트 개요](../plan/01_project_overview.md)
- [아키텍처 설계](../plan/02_architecture_details.md)
- [구현 단계별 계획](../plan/03_implementation_steps.md)

---

## 💻 사용 방법

### 코드 구현 시
1. [technical_implementation.md](technical_implementation.md)에서 해당 모듈 찾기
2. 코드 예시 참고하여 구현
3. 하이퍼파라미터는 해당 문서의 추천값 사용

### 프로젝트 구조 설정 시
1. [project_structure.md](project_structure.md)의 디렉토리 구조 참고
2. 권장 구조대로 폴더 생성
3. 파일 명명 규칙 준수

### 논문 참고 시
1. [references.md](references.md)에서 관련 논문 찾기
2. 핵심 아이디어 및 적용 방법 확인
3. 외부 코드 저장소 참고 가능

---

**작성일**: 2025-11-04
**버전**: 1.0
**최종 수정**: plan/docs 폴더 분리 완료
