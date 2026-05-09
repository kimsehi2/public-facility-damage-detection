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

<img width="1920" height="1080" alt="Image" src="https://github.com/user-attachments/assets/0fdff894-5227-4a1f-bbdc-4567b57447e1" />
<img width="1920" height="1080" alt="Image" src="https://github.com/user-attachments/assets/3f1b1a2b-264e-430a-bae7-11f8e1d0c4fe" />
<img width="1920" height="1080" alt="Image" src="https://github.com/user-attachments/assets/8dc3c98a-9c39-426b-8e05-0fadb79aaa4b" />
<img width="1920" height="1080" alt="Image" src="https://github.com/user-attachments/assets/a40e00eb-7d4a-4bd4-85b5-d0b5c91bc966" />
<img width="1920" height="1080" alt="Image" src="https://github.com/user-attachments/assets/ea22c669-028c-48c6-865d-c2959a70ad41" />
<img width="1920" height="1080" alt="Image" src="https://github.com/user-attachments/assets/ffbeef64-e242-4f32-9c68-00ff8e659acd" />
<img width="1920" height="1080" alt="Image" src="https://github.com/user-attachments/assets/93cf9cca-f1b3-402b-b2f6-dc188b0ab708" />
<img width="1920" height="1080" alt="Image" src="https://github.com/user-attachments/assets/91838d49-6ed1-4156-9e6e-b3ab0bc84b7a" />
<img width="1920" height="1080" alt="Image" src="https://github.com/user-attachments/assets/a2924118-2e0f-429f-8c69-09ddba5f961d" />
<img width="1920" height="1080" alt="Image" src="https://github.com/user-attachments/assets/e5a6e58f-bc8b-4c87-a12d-dbcdaf900fad" />
<img width="1920" height="1080" alt="Image" src="https://github.com/user-attachments/assets/d7a6f201-2966-4024-8b2a-a90645558ced" />
<img width="1920" height="1080" alt="Image" src="https://github.com/user-attachments/assets/3377522c-b993-4875-a347-571ae5c82248" />
<img width="1920" height="1080" alt="Image" src="https://github.com/user-attachments/assets/71202435-e775-488e-9c77-cccc54a15a37" />
<img width="1920" height="1080" alt="Image" src="https://github.com/user-attachments/assets/cdee1dfc-2e46-451e-8ba3-1523d7ef0c05" />
<img width="1920" height="1080" alt="Image" src="https://github.com/user-attachments/assets/aa62692a-bfca-4cd6-93aa-12ca2d6e78b4" />
<img width="1920" height="1080" alt="Image" src="https://github.com/user-attachments/assets/2380e014-27ae-42df-b24d-31590a5b0164" />
<img width="1920" height="1080" alt="Image" src="https://github.com/user-attachments/assets/2eceb276-a6b6-4f17-82e1-1385011841f7" />
<img width="1920" height="1080" alt="Image" src="https://github.com/user-attachments/assets/28686bce-d4cd-40df-8e0d-949849c7d91e" />
<img width="1920" height="1080" alt="Image" src="https://github.com/user-attachments/assets/b9fc8060-c109-46fb-97f4-d2c5e4088b12" />
<img width="1920" height="1080" alt="Image" src="https://github.com/user-attachments/assets/5d9696dd-e3be-4ef5-b8cb-8db652b1c68f" />
<img width="1920" height="1080" alt="Image" src="https://github.com/user-attachments/assets/225cf8e1-aaa4-43d0-96a4-cd94a0cecdd6" />
<img width="1920" height="1080" alt="Image" src="https://github.com/user-attachments/assets/5d9ec803-e386-4e6f-a3e5-97fda4b1a087" />
<img width="1920" height="1080" alt="Image" src="https://github.com/user-attachments/assets/b01a9f02-63f6-4c58-82ea-94ff7e0315f0" />
<img width="1920" height="1080" alt="Image" src="https://github.com/user-attachments/assets/77e999b4-6fa5-4fd6-a213-881bef0c64fe" />
<img width="1920" height="1080" alt="Image" src="https://github.com/user-attachments/assets/c54c91d3-823b-4566-bd43-a27812354f99" />
<img width="1920" height="1080" alt="Image" src="https://github.com/user-attachments/assets/2181a901-1089-4e6d-9833-ec5d4cadb186" />
<img width="1920" height="1080" alt="Image" src="https://github.com/user-attachments/assets/2fa5b172-dc73-4ee8-b899-41e868f57106" />
<img width="1920" height="1080" alt="Image" src="https://github.com/user-attachments/assets/9b573c58-b97e-47aa-95ce-9fbddd422e21" />
<img width="1920" height="1080" alt="Image" src="https://github.com/user-attachments/assets/4f37ca7d-19aa-40a2-a7d0-50dfec8e7bfa" />
<img width="1920" height="1080" alt="Image" src="https://github.com/user-attachments/assets/95dba83f-dedf-41e6-9a58-672f2cf441c1" />
<img width="1920" height="1080" alt="Image" src="https://github.com/user-attachments/assets/645f572e-5c3c-4438-b137-58b1bfb95a47" />
<img width="1920" height="1080" alt="Image" src="https://github.com/user-attachments/assets/3f56e0a4-bf67-4b46-a1fd-dcbd593642e7" />
