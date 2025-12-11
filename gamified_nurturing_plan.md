# 게임화된 AI 육성 인터페이스 고도화 계획 (Gamified Application Plan)

## 1. 목표 (Objective)
기존의 정적인 텍스트/이미지 위주의 AI 관리 화면을 탈피하여, 사용자가 AI 캐릭터와 감정적으로 교감하고 실제로 "육성"하는 느낌을 받을 수 있는 게임 스타일의 인터랙티브 UI/UX로 고도화합니다.

## 2. 디자인 및 경험 전략 (Design & UX Strategy)

### A. 살아있는 캐릭터 (Live Character)
*   **동적 애니메이션**: 정지된 이미지가 아닌, 계속해서 움직이는 Lottie 애니메이션 또는 Rive 애니메이션을 적용합니다.
*   **상태 기반 행동 (State-based Behavior)**:
    *   **Idle (평상시)**: 숨쉬기, 두리번거리기, 윙크 등 자연스러운 대기 동작.
    *   **Happy (기쁨)**: 쓰다듬거나 대화가 즐거울 때 웃거나 점프.
    *   **Hungry/Sad (배고픔/슬픔)**: 기운 없이 축 처지거나 배를 움켜쥐는 동작.
    *   **Eating (식사)**: 먹이를 줄 때 먹는 모션.

### B. 직관적인 상호작용 (Tactile Interaction)
*   **터치 & 드래그**: 버튼 클릭뿐만 아니라, 캐릭터를 직접 터치하거나 문지르는 드래그 제스처로 "쓰다듬기" 구현.
*   **즉각적인 피드백**: 상호작용 시 파티클 효과(하트, 별 등)와 햅틱 피드백(진동) 제공.

### C. 몰입형 환경 (Immersive Environment)
*   **배경 변화**: AI의 성격(페르소나)이나 레벨에 따라 배경 테마 변경.
*   **상태바의 게임화**: 단순 프로그레스 바 대신, 게임 HP/MP 바와 유사한 디자인 적용.

## 3. 기술적 구현 계획 (Implementation Details)

### 1단계: 패키지 및 자산 준비
*   `lottie`: 벡터 애니메이션 렌더링을 위해 추가.
*   `flutter_animate`: UI 등장 및 상태 변화 효과용.
*   **Assets**: 테스트용 Lottie 파일 확보 (무료 라이브러리 활용 또는 네트워크 로딩).

### 2단계: `CharacterDisplay` 위젯 구현
*   `screens/components/character_display.dart` 생성.
*   AI의 현재 상태(`happiness`, `hunger`, `dialogue_sentiment`)를 입력받아 적절한 애니메이션 파일을 선택하여 재생하는 로직 구현.
*   제스처 감지기(`GestureDetector`)를 통해 쓰다듬기 기능 내장.

### 3단계: `HomeScreen` 리팩토링
*   기존 리스트 형태의 UI를 카드형 또는 캐러셀(Carousel) 형태로 변경하여 캐릭터에 집중할 수 있도록 배치.
*   배경 레이어와 캐릭터 레이어 분리.
*   먹이 주기 버튼 클릭 시 먹이 아이콘이 캐릭터 입으로 날아가는 애니메이션 구현.

### 4단계: 파티클 시스템 (Visual Effects)
*   상호작용 성공 시 화면에 하트나 반짝임 효과가 퍼지는 오버레이 위젯 구현.

## 4. 파일 구조 변경 (File Changes)
*   `pubspec.yaml`: 의존성 추가.
*   `lib/widgets/character_widget.dart`: (신규) 캐릭터 애니메이션 및 인터랙션 담당.
*   `lib/screens/home_screen.dart`: (수정) 새로운 위젯 적용 및 레이아웃 변경.
