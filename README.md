# 🏙️ AI 기반 스마트 공공시설물 관리 플랫폼


## 📌 프로젝트 개요

노후 공공시설물 민원 건수가 매년 증가하고, 행정 처리 병목 현상으로 인한 지연 문제를 해결하기 위해  
**AI 이미지 분석 + LLM 기반 자동화**를 결합한 스마트 공공시설물 관리 플랫폼입니다.

- 2024년 민원 신고 건수 **1,243.5만 건** (2021년 대비 6배 증가)
- 전체 민원의 약 **90%** 가 안전 및 생활불편 관련
- 5건 중 1건은 '진행중' 상태로 행정 절차 지연 발생



## 🔧 시스템 구성

```
신고자
 ├── 챗봇으로 민원 접수
 ├── 시설물 사진 업로드
 │    ├── YOLO Detection     → 시설물 탐지 및 파손 여부 판단
 │    ├── Feature Matching   → 중복 민원 여부 판단 (SIFT)
 │    └── Segmentation       → 파손율 측정
 └── DB 저장 (유저/신고/긴급도/견적/사진/그룹)

관리자
 ├── 대시보드          → 민원 현황 실시간 모니터링
 ├── LLM 보고서        → RAG 기반 견적 보고서 자동 생성
 └── 챗봇             → 민원 요약 및 질의응답
```



## 🛠 구현 기술

### 1. YOLO Detection
- 공공시설물 파손 여부 탐지
- AI Hub 노후 시설물 이미지 **239,300장** 활용
- 데이터 전처리(라벨 수정 및 정제) 약 **57,600개** 진행
- 모델 비교 후 **YOLO26n-obb** 최종 선정 (mAP@50: 0.923)

### 2. Feature Matching
- 중복 민원 여부 판단
- ORB vs SIFT 비교 후 **SIFT** 선정 (회전·크기·시점 변화에 강인)
- 매칭점 ≥ 15개를 동일 객체 기준으로 설정

### 3. YOLO Segmentation
- 파손 면적 / 전체 면적 비율로 파손율 계산
- Roboflow 기반 total / damage 라벨링 약 **2,000개** 진행
- 모델 비교 후 **YOLOv8m-seg** 최종 선정 (mAP@50: 0.806)

### 4. LLM (RAG 기반)
- **관리자 챗봇**: gemma4:e4b + qwen3:4b — 민원 현황 질의응답
- **보고서 생성**: gemma4:e4b — 기존 DB → Vector DB 변환 후 RAG 기반 견적 보고서 자동 생성
- **신고자 챗봇**: gemma4:e2b — 신고 현황 안내

### 5. 긴급도 계산
```
긴급도 = 객체위험계수 × [(위치위험도×0.3) + (민원빈도×0.2) + (파손도×0.3) + (방치기간×0.2)]
```
- 서울시설공단, 포항시설관리공단, 포항남구청 공무원 **9명** 대상 설문조사로 가중치 도출



## 📊 모델 성능 요약

| 모델 | Precision | Recall | mAP@50 |
|---|---|---|---|
| YOLO26n-obb (Detection) | 0.906 | 0.869 | 0.923 |
| YOLOv8m-seg (Segmentation) | 0.868 | 0.777 | 0.806 |



## 💡 기대효과

| 영역 | 효과 |
|---|---|
| 행정 프로세스 효율화 | AI 현장 방문 최소화, LLM 보고서 자동 생성, 중복 신고 차단 |
| 자원 및 예산 최적화 | 실시간 모니터링, 긴급도 기반 우선 배치, 수리비 자동 산출 |
| 생활 밀착형 안전 | 교통약자 보호구역 우선 보수, 선제적 유지보수, 시민 만족도 향상 |



## 🛠 사용 기술

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![YOLO](https://img.shields.io/badge/YOLO-00FFFF?style=flat&logo=yolo&logoColor=black)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat&logo=ollama&logoColor=white)

- **AI 모델**: YOLO (Detection, Segmentation), SIFT (Feature Matching)
- **LLM**: gemma4:e4b, gemma4:e2b, qwen3:4b (Ollama)
- **RAG**: Vector DB 기반 보고서 생성
- **라벨링**: Roboflow
- **데이터**: AI Hub 노후 시설물 이미지



## 👥 팀원

| 이름 | 역할 |
|---|---|
| 김세희 | Roboflow 라벨링, YOLO Segmentation 모델 개발 |
| 송노건 | LLM 개발, PPT |
| 양호준 | 팀장, LLM 개발, 웹페이지 개발 |
| 이소현 | Roboflow 라벨링, PPT |
| 이호원 | Roboflow 라벨링, YOLO Detection 모델 개발 |
