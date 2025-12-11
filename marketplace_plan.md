# AI 에셋 마켓플레이스 구현 계획

## 목표
사용자가 AI 프롬프트, 학습 데이터(지식), 또는 페르소나(유전자)와 같은 디지털 자산을 거래할 수 있는 마켓플레이스를 구축합니다. 이를 통해 생태계를 활성화하고 사용자 간의 가치 교환을 촉진합니다.

## 구현 상세

### 1. 백엔드 (`NAAI_api/ai_backend/main.py`)

#### 데이터 모델 (Firestore & Pydantic)
*   `Asset`: 판매 등록된 아이템
    *   `id`: UUID
    *   `type`: `prompt`, `knowledge` (text content), `persona` (tags config)
    *   `title`: 아이템 제목
    *   `description`: 설명
    *   `content`: 실제 내용 (구매 전에는 일부만 보이거나 숨김 처리 필요하지만, 초기 단계에서는 클라이언트에서 처리)
    *   `preview`: 미리보기 내용 (옵션)
    *   `price`: 가격 (가상의 Credits/Points)
    *   `sellerId`: 판매자 ID
    *   `authorName`: 판매자 이름 (표시용)
    *   `createdAt`: 등록일
    *   `salesCount`: 판매 횟수

*   `Transaction`: 거래 로그
    *   `id`: UUID
    *   `assetId`: 구매한 자산 ID
    *   `buyerId`: 구매자 ID
    *   `sellerId`: 판매자 ID
    *   `price`: 거래 당시 가격
    *   `timestamp`: 거래 일시

#### API 엔드포인트
*   `GET /marketplace/assets`: 판매 중인 자산 목록 조회 (필터링 가능)
*   `POST /marketplace/assets`: 자산 판매 등록
*   `POST /marketplace/assets/{asset_id}/buy`: 자산 구매
    *   구매 로직: 구매자 포인트 차감 -> 판매자 포인트 증가 -> Transaction 기록 -> (필요 시) 구매자에게 Asset 권한 부여 또는 소유 목록에 추가.
*   `GET /users/{user_id}/assets`: 내가 구매한/보유한 자산 조회 (Inventory)

### 2. 프론트엔드 (`NAAI_app/na_ai_app`)

#### 화면 및 UI
*   `MarketplaceScreen`:
    *   **자산 목록**: 카테고리별(프롬프트, 지식, 페르소나) 탭 또는 리스트.
    *   **자산 카드**: 제목, 가격, 설명, 판매자 표시.
    *   **구매 모달**: 상세 정보 확인 및 '구매하기' 버튼.
*   `CreateAssetScreen` (또는 모달):
    *   판매할 자산 정보 입력 (제목, 프롬프트 내용, 가격 등).
*   `InventoryScreen` (또는 마이페이지 내 탭):
    *   구매한 자산 목록 확인 및 사용(복사 등).

#### 로직
*   `http` 패키지 사용하여 API 연동.
*   포인트(Credit) 잔액 표시 (User 모델에 `credits` 필드 필요, 없으면 0으로 간주).

## 단계별 실행
1.  **Backend**: `Asset`, `Transaction` 모델 정의 및 API 구현. `User` 모델에 `credits` 필드 추가(기본값 100).
2.  **Frontend**: `MarketplaceScreen` UI 골격 생성.
3.  **Integration**: 리스트 조회 및 판매 등록 기능 연동.
4.  **Integration**: 구매 기능 연동 및 테스트.
