# 최재훈 (Matagi)

**AI / Data Engineer · Backend Developer**

LLM 에이전트, 데이터 파이프라인, 백엔드 서비스를 연결해 실제 운영 문제를 해결합니다.

[Portfolio](https://matagi-profile.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/cjh-matagi/) · [GitHub](https://github.com/kr-MATAGI)

## 한눈에 보기

Cafe24 플랫폼개발본부 CSD팀에서 데이터 수집부터 분석, 자동화, AI 서비스까지 이어지는 시스템을 개발합니다. 이전에는 대규모 작업 처리 백엔드와 차량용 내비게이션 소프트웨어를 개발했고, 대학원에서는 한국어 자연어처리를 연구했습니다.

- **AI 응용:** LangGraph 기반 멀티에이전트 분석, LLM 평가·구조화 출력, 검색 및 도구 라우팅
- **데이터·백엔드:** Databricks와 Airflow 파이프라인, FastAPI 서비스, PostgreSQL, 메시지 큐
- **운영과 보안:** 자동화, 데이터 정합성, OAuth/JWT, RLS, HMAC, 프롬프트 인젝션 방어

## 주요 성과

- **약 2.8만 개 자사몰 품질 진단:** Playwright 검사를 단일 페이지 로드로 통합해 네트워크 비용 약 83%, 소요시간 약 60% 절감.
- **약 3만 개 Cafe24 PRO 몰:** Google Search Console 등록과 검색 성과 일일 수집을 자동화하고, 데이터 집계 오차를 개선.
- **월 5천만 → 3억 건 이상:** HotSeller에서 PostgreSQL과 RabbitMQ·Redis 기반 작업 처리 구조를 개선해 월간 처리 가능 용량 확대.
- **5.5만 행 고객 상담 데이터:** LLM 추출·임베딩·클러스터링으로 VoC를 분석하고 개인화 FAQ·코칭 에이전트 구조 설계.

## 주요 프로젝트

### Cafe24 PRO FullAuto Service 및 부가서비스 리팩토링

현재 Cafe24 PRO FullAuto Service와 부가서비스 리팩토링을 진행하고 있습니다.

### 멀티에이전트 데이터 분석

자연어 질문을 Databricks Genie, Vector Search, SQL 워커에 라우팅하는 LangGraph 기반 분석 시스템을 구축했습니다. 구조화 출력 검증, 라우팅 루프 방지, self-correction을 적용했습니다.

`Python` `LangGraph` `Databricks` `Vector Search`

### 자사몰 진단 및 SEO 자동화

UI·구매 퍼널 진단을 자동화하고, 대규모 Google Search Console 등록과 일일 수집 파이프라인을 구축했습니다. 네트워크·리소스·JavaScript 오류를 함께 수집하고, 수집 데이터의 중복과 집계 오차를 개선했습니다.

`Python` `Playwright` `Airflow` `S3` `Databricks`

### AI Commerce Analytics & VoC

FastAPI 데이터 서비스와 성과 분석 대시보드를 개발하고, 고객 상담 분석을 바탕으로 FAQ·코칭 에이전트 구조를 설계했습니다. OAuth/JWT, PostgreSQL RLS와 HMAC을 활용한 접근 제어를 다뤘습니다.

`FastAPI` `PostgreSQL` `Redis` `LLM` `SHAP`

> 위 프로젝트는 실무 작업을 요약한 내용입니다. 공개 코드와 연구는 아래 저장소에서 확인할 수 있습니다.

## 공개 저장소

| 프로젝트 | 내용 |
| --- | --- |
| [KT G2P Prototype](https://github.com/kr-MATAGI/KT-G2P-Prototype) | 한국어 TTS 전처리를 위한 발음 변환 모델과 WER/PER 평가 |
| [NER Model](https://github.com/kr-MATAGI/NER-Model) | BERT/ELECTRA, LSTM/CRF 및 형태소 자질을 활용한 한국어 개체명 인식 |
| [NER Research Projects](https://github.com/kr-MATAGI/NER-kr) | KLUE·국립국어원 데이터를 활용한 한국어 SpanNER 연구 |
| [KorLex API](https://github.com/kr-MATAGI/KorLex-API) | 한국어 어휘의미망의 신셋과 어휘 관계를 조회하는 API |
| [De-identification NER Datasets](https://github.com/kr-MATAGI/De-identification-NER-Datasets) | 개인정보 비식별화 개체명 데이터셋 생성 및 후처리 |
| [Table Parser](https://github.com/kr-MATAGI/Table-Parser) | 표와 정보상자 구조를 추출하는 데이터 전처리 도구 |

## 기술 스택

- **Languages:** Python, C++, Java
- **AI:** LangGraph, LangChain, PyTorch, TensorFlow, Hugging Face, OpenAI API, Gemini API
- **Backend & Data:** FastAPI, PostgreSQL, MySQL, Redis, RabbitMQ, Kafka
- **Platform & Operations:** Databricks, Airflow, AWS, Docker, Kubernetes, Linux, Playwright, n8n

## 경력

**Cafe24** · Developer, 플랫폼개발본부 CSD팀 · 2025.08–현재

현재 Cafe24 PRO FullAuto Service 및 부가서비스 리팩토링을 진행 중입니다. 이전 FGS팀에서 데이터 파이프라인, 멀티에이전트 분석, 데이터 서비스와 이커머스 운영 자동화를 담당했습니다.

**HotSeller** · Core Backend Developer · 2023.07–2024.10

Python 기반 SNS 마케팅 솔루션과 대규모 작업 처리 시스템 개발·운영.

**NAVIS-AMS** · HMI Software Developer · 2019.01–2020.06

C++ 기반 벤츠 내비게이션 온라인 기능 및 Android 프로토타입 개발.

## 학력과 연구

- **부산대학교** · 정보융합공학 석사, AI 전공 · 2021.09–2023.08
- **동아대학교** · 컴퓨터공학 학사 · 2013.03–2019.02
- **자격:** ADsP, 정보처리기사, 리눅스마스터 2급

<details>
<summary>논문 보기</summary>

- [지식 베이스를 활용한 심층학습 기반의 한국어 발음 변환](https://www.dbpia.co.kr/journal/detail?nodeId=T16857208) · 석사학위논문, 2023
- [음운 지식베이스를 활용한 딥러닝 기반 한국어 발음열 변환](https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE11488011) · KCC 2023, 우수논문상
- [심층 학습 분류 문제로 접근한 문맥 기반 한국어 숫자 발음열 변환](https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE11488045) · KCC 2023
- [개체명 인식에서 품사 표현의 방법과 입력 위치의 영향 분석](https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE11498488) · KIICE 2023
- [개인정보 비식별화를 위한 개체명 유형 재정의와 학습데이터 생성 방법](https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE11077874) · KIICE 2022

</details>
