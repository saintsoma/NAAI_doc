# NAAI 프로젝트 구현 계획 (Implementation Plan)

## 1. 프로젝트 개요
*   **프로젝트명**: NAAI (개인 맞춤형 AI 파트너)
*   **목표**: 사용자와의 상호작용을 통해 성장하고 진화하는, 인생의 동반자 또는 게임 캐릭터와 같은 개인 맞춤형 AI 파트너 개발.
*   **핵심 기술 스택**:
    *   **Frontend**: Flutter (크로스 플랫폼 모바일 앱)
    *   **Backend (AI)**: Python (FastAPI/Flask, LangChain, RAG용 ChromaDB)
    *   **Cloud Functions**: Node.js (서버리스 로직을 위한 Firebase Functions)
    *   **Infrastructure**: Firebase, Docker

## 2. 1단계: 기초 구축 (Phase 1: Foundation - 진행 중)
이 단계의 목표는 기본 아키텍처와 데이터 흐름을 확립하는 것입니다.

### 2.1 프론트엔드 (Flutter - `NAAI_app/na_ai_app`)
*   [x] **프로젝트 스캐폴딩**: Flutter 프로젝트 구조 설정.
*   [x] **기본 UI 구현**:
    *   대화 인터페이스 (메시지 버블, 입력창).
    *   캐릭터 뷰 (아바타 표시 영역).
    *   네비게이션 (하단 탭, 기본 라우팅).
*   [ ] **상태 관리**: 대화 기록 및 캐릭터 상태를 위한 견고한 상태 관리 구현 (Provider/Riverpod/Bloc).
*   [ ] **API 연동**: UI와 Python 백엔드 및 Firebase 연결.

### 2.2 백엔드 (Python - `NAAI_api/ai_backend`)
*   [x] **서버 설정**: 기본 `main.py` 진입점 구성.
*   [x] **RAG 설정**: 장기 기억을 위한 Vector DB (`chroma_db` 폴더) 설정 확인.
*   [ ] **LLM 연동**: OpenAI 또는 로컬 LLM API 연결.
*   [ ] **API 엔드포인트**:
    *   `POST /chat`: 사용자 메시지 수신, 문맥 검색(Context Retrieval), 답변 생성.
    *   `POST /learn`: 텍스트/파일을 수집하여 Vector DB 업데이트.

### 2.3 클라우드 함수 (`NAAI_api/functions`)
*   [x] **환경 설정**: 개발(Dev)/배포(Prod) 환경 설정 스크립트.
*   [ ] **사용자 관리**: 인증(Auth) 트리거, 프로필 생성 로직.
*   [ ] **알림 (Notifications)**: 능동적인 AI 메시지를 위한 푸시 알림.

## 3. 2단계: 핵심 성장 메커니즘 (Phase 2: Core Growth Mechanics - 다음 단계)
"성장"과 "개인화" 기능을 본격적으로 구현합니다.

### 3.1 데이터 수집 및 학습
*   **명시적 학습**: PDF, TXT 파일 업로드 UI 및 백엔드 파이프라인 (청킹 및 ChromaDB 임베딩).
*   **암묵적 학습**: (권한 필요) 로그 및 활동 데이터를 분석하여 사용자 패턴 학습.
*   **메모리 관리**: 단기 기억(세션)과 장기 기억(Vector DB)의 구분 및 관리.

### 3.2 시각적 진화 및 게이미피케이션
*   **능력치 시스템**: 속성 정의 (지능, 공감, 창의성 등).
*   **동적 아바타**: 능력치 변화에 따라 아바타 에셋 변경.
*   **시각화**: 앱 내에서 현재 능력치를 보여주는 레이더 차트 등 시각화 요소 구현.

### 3.3 능동성 (Proactivity)
*   **스케줄 작업**: 매일 로그를 분석하여 사용자가 먼저 말을 걸지 않아도 "좋은 아침" 인사나 요약 메시지 전송.
*   **상황 인지**: 캘린더 데이터 등을 기반으로 "오늘 바빠 보이시네요"와 같은 상황 맞춤형 반응.

## 4. 3단계: 생태계 및 확장 (Phase 3: Ecosystem - 미래)
*   **마켓플레이스**: 프롬프트 템플릿이나 학습된 "스킬" 거래.
*   **소셜**: 다른 사용자의 AI와 내 AI가 대화 (두 에이전트 간의 시뮬레이션).
*   **B2B API**: 기업이 특정 고성능 페르소나를 임대하여 사용할 수 있도록 API 제공.

## 5. 디렉토리 구조도
```
NAAI/
├── 00.Documents/
│   └── NAAI_doc/       # 기획서, 계획, 프레젠테이션 (이동됨)
├── 99.Implements/
│   ├── NAAI_app/
│   │   └── na_ai_app/  # Flutter 애플리케이션
│   └── NAAI_api/
│       ├── ai_backend/ # Python AI 서버 (RAG, LLM)
│       └── functions/  # Firebase Cloud Functions
```
