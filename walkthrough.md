# NAAI 개발자 워크스루 (Developer Walkthrough)

이 문서는 NAAI 프로젝트를 로컬 환경에서 설정하고 실행하는 방법을 안내합니다.

## 필수 준비 사항 (Prerequisites)
*   **Flutter SDK**: 최신 안정(stable) 버전.
*   **Python**: 3.9 이상.
*   **Node.js**: 16 이상 (Firebase Functions용).
*   **Docker**: (선택 사항, 백엔드 컨테이너화 실행 시).

---

## 1. Flutter 앱 실행 (Frontend)

모바일 애플리케이션은 Flutter로 제작되었습니다.

1.  앱 디렉토리로 이동:
    ```bash
    cd /Users/somasoo/Project/NAAI/99.Implements/NAAI_app/na_ai_app
    ```

2.  의존성 패키지 설치:
    ```bash
    flutter pub get
    ```

3.  앱 실행 (에뮬레이터/시뮬레이터 선택):
    ```bash
    flutter run
    ```
    *   *참고*: Android Emulator 또는 iOS Simulator가 실행 중이어야 합니다.

---

## 2. AI 백엔드 실행 (Python)

RAG 및 LLM 상호작용을 담당하는 핵심 AI 로직이 이곳에 있습니다.

1.  백엔드 디렉토리로 이동:
    ```bash
    cd /Users/somasoo/Project/NAAI/99.Implements/NAAI_api/ai_backend
    ```

2.  가상 환경 생성 및 활성화:
    ```bash
    python -m venv venv
    source venv/bin/activate  # Windows: venv\Scripts\activate
    ```

3.  의존성 패키지 설치:
    ```bash
    pip install -r requirements.txt
    ```

4.  환경 변수 설정:
    *   `.env` 파일을 생성하고(없는 경우) 필요한 키를 추가하세요 (예: `OPENAI_API_KEY`, `CHROMA_DB_PATH`).

5.  서버 실행:
    ```bash
    ./run.sh
    # 또는 수동 실행: uvicorn main:app --reload
    ```

---

## 3. Cloud Functions 실행

1.  functions 디렉토리로 이동:
    ```bash
    cd /Users/somasoo/Project/NAAI/99.Implements/NAAI_api/functions
    ```

2.  의존성 설치:
    ```bash
    npm install
    ```

3.  로컬 실행 (Firebase CLI 필요):
    ```bash
    ./emul_run.sh
    # 또는: firebase emulators:start
    ```

---

## 4. 문제 해결 (Troubleshooting)

*   **Bad CPU type in executable**: Apple Silicon (M1/M2/M3) 사용 시 `fd` 등의 도구에서 이 오류가 발생하면, arm64 버전을 사용하거나 Rosetta가 설치되어 있는지 확인하세요.
*   **Connection Refused (Flutter -> Localhost)**:
    *   Android Emulator에서 `localhost`는 에뮬레이터 자체를 의미합니다. 호스트 머신(컴퓨터)의 로컬호스트에 접속하려면 `10.0.2.2`를 사용하세요.
    *   네트워크 오류는 `flutter logs`를 통해 자세히 확인할 수 있습니다.
