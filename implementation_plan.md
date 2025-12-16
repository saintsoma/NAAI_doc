# NAAI 프로젝트 구현 계획 (Implementation Plan) - UPDATED

## 1. 프로젝트 개요
*   **프로젝트명**: NAAI (개인 맞춤형 AI 파트너)
*   **목표**: 사용자와의 상호작용을 통해 성장하고 진화하는, 인생의 동반자 또는 게임 캐릭터와 같은 개인 맞춤형 AI 파트너 개발.
*   **핵심 기술 스택**:
    *   **Frontend**: Flutter (크로스 플랫폼 모바일 앱)
    *   **Backend (AI)**: Python (FastAPI, LangChain, RAG용 ChromaDB) + Google Gemini
    *   **Cloud Functions**: Node.js (서버리스 스케줄러 및 알림)
    *   **Infrastructure**: Firebase, Docker

## 2. 1단계: 기초 구축 (Phase 1: Foundation - 완료)
이 단계의 목표는 기본 아키텍처와 데이터 흐름을 확립하는 것입니다.

### 2.1 프론트엔드 (Flutter - `NAAI_app/na_ai_app`)
*   [x] **프로젝트 스캐폴딩**: Flutter 프로젝트 구조 설정.
*   [x] **기본 UI 구현**: 대화 인터페이스, 캐릭터 뷰, 네비게이션.
*   [x] **상태 관리**: `setState` 및 `provider`(예정)를 통한 상태 흐름 제어. `ApiService` 분리 완료.
*   [x] **API 연동**: `http` 패키지와 `ApiService`를 통한 Python 백엔드 통신 및 스트리밍 채팅 구현.

### 2.2 백엔드 (Python - `NAAI_api/ai_backend`)
*   [x] **서버 설정**: FastAPI 기반 서버 구축 (`main.py`).
*   [x] **RAG 설정**: ChromaDB 및 Google Gemini Embeddings 연동 완료.
*   [x] **LLM 연동**: Google Gemini Pro (Stream Chat) 연동 완료.
*   [x] **API 엔드포인트**:
    *   `POST /ai/{ai_id}/chat`: RAG 문맥 검색 + 피드백 반영 + 스트리밍 응답.
    *   `POST /kb/upload`: KB 업로드 및 임베딩.
    *   `GET /ai_models`: 사용자별 AI 목록 조회 및 레벨 계산.

### 2.3 클라우드 함수 (`NAAI_api/functions`)
*   [x] **환경 설정**: 개발(Dev)/배포(Prod) 환경 설정 스크립트.
*   [x] **스케줄러**: 매시간 AI 상태(배고픔, 심심함) 체크 및 알림 생성 (`checkAiProactiveStatus`).
*   [x] **알림 (Notifications)**: Firestore `notifications` 컬렉션 연동 및 Flutter `NotificationScreen` 구현.

## 3. 2단계: 핵심 성장 메커니즘 (Phase 2: Core Growth Mechanics - 완료)
"성장"과 "개인화" 기능을 본격적으로 구현했습니다.

### 3.1 데이터 수집 및 학습
*   [x] **명시적 학습**: PDF, TXT 파일 업로드 UI 및 백엔드 파이프라인.
*   [x] **암묵적 학습**:
    *   **위치(Location)**: `Geolocator` 이용한 좌표 수집 및 지오코딩(주소 변환).
    *   **생활 패턴**: 일정(Calendar), 문자(SMS), 통화(Call Log) 데이터 수집.
    *   **보안**: 민감 키워드 필터링(클라이언트) 및 전화번호 마스킹(서버).
    *   **장기 기억**: 수집된 데이터를 자연어로 변환하여 RAG에 저장.
*   [x] **강화 학습**: 채팅 피드백(좋아요/싫어요) 기반의 응답 스타일 조정.

### 3.2 시각적 진화 및 게이미피케이션
*   [x] **능력치 시스템**: 스탯(Logic, Empathy, Creativity) 도입 및 상호작용(`feed`, `pet`) 시 상승.
*   [x] **레벨업 시스템**: KB 포인트 + 메시지 수 + 스탯 총합 기반의 레벨(1~5) 및 Avatar Color 변경.
*   [x] **동적 아바타**: `CharacterView` 개선. 레벨에 따른 오라(Aura) 효과 및 스탯별 액세서리(학사모, 하트 등) 시각화.
*   [x] **인터랙션**: 먹이주기/쓰다듬기 시 애니메이션 및 이펙트.

### 3.3 능동성 (Proactivity)
*   [x] **스케줄 작업**: Cloud Scheduler를 통해 AI의 Hunger 증가 및 Happiness 감소, 상태 악화 시 알림 발송.
*   [x] **상황 인지**: 암묵적 학습으로 수집된 위치/일정 정보를 대화 컨텍스트(RAG)로 활용.

## 4. 3단계: 생태계 및 확장 (Phase 3: Ecosystem - 1차 구현 완료)
*   [x] **마켓플레이스**:
    *   **Backend**: `Asset` 모델, 매물 등록/조회/구매 API, 트랜잭션 기반 크레딧 거래.
    *   **Frontend**: `MarketplaceScreen`에서 에셋 탐색 및 구매, 판매 등록 구현.
*   [x] **소셜**: AI 간 대화 시뮬레이션 (`/ai/interaction`) 기능 존재.
*   [x] **AI 컨테스트**: 사용자 AI 간 랭킹 및 투표 시스템 UI 구현.

## 5. 남은 과제 및 개선 사항
*   [ ] **배포 및 테스트**: 앱 스토어 배포 준비, 클라우드 인프라(GCP/AWS) 정식 배포.
*   [ ] **결제 연동**: 앱 내 결제(IAP)를 통한 실제 크레딧 충전.
*   [ ] **고도화**: 음성 대화(STT/TTS), 더 정교한 3D 아바타, 멀티 에이전트 협업.
*   [ ] **보안 강화**: 실제 운영 환경에서의 개인정보 보호 정책(Privacy Policy) 검토 및 동의 절차 UI.

## 6. 디렉토리 구조도
```
NAAI/
├── 00.Documents/
│   └── NAAI_doc/       # 기획서, 계획, 프레젠테이션 (이동됨)
├── 99.Implements/
│   ├── NAAI_app/
│   │   └── na_ai_app/  # Flutter 애플리케이션
│   ├── NAAI_api/
│   │   ├── ai_backend/ # Python AI 서버 (RAG, LLM)
│   │   └── functions/  # Firebase Cloud Functions (Scheduler)
```
