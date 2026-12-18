# 숨스코어 (BreathScore)

공공데이터포털의 **한국환경공단 에어코리아 대기오염정보**를 활용해 야외 활동 적합도를 **0~100점의 ‘숨 점수’**로 변환하고, 관심 지역 북마크와 나만의 숨결 일기를 기록하는 **Y2K 픽셀 스타일 Flutter 웹 애플리케이션**입니다.

- **배포 URL:** `https://cruelsummerl3.github.io/breath_score/`
- **개발 환경:** Flutter Web, Firebase (Authentication, Cloud Firestore), GitHub Pages

---

## 1. 프로젝트 주제

### 선정 공공데이터 API
- **출처:** 공공데이터포털 (`data.go.kr`)
- **API 명:** 한국환경공단_에어코리아_대기오염정보 (`getCtprvnRltmMesureDnsty`)
- **활용 데이터:** 시/도별 실시간 측정소 이름(`stationName`), 미세먼지(`pm10Value`), 초미세먼지(`pm25Value`), 통합대기환경지수(`khaiValue`)

### 서비스 기획 의도
단순히 `PM10`, `PM2.5` 수치를 표로 나열하는 기존 대기오염 조회 앱과 달리, 사용자가 "지금 나가서 러닝·산책·환기를 해도 될까?"를 1초 만에 직관적으로 판단할 수 있도록 기획했습니다.
- 수치를 숨 점수(0~100점)로 가공해 점수별 활동 배지(`[RUN]`, `[WALK]`, `[MASK]`, `[HOME]`)를 제공합니다.
  - 계산식: `SCORE = 100 - (PM2.5 * 1.1) - (PM10 * 0.3)`
- 밝고 직관적인 블루·옐로우·화이트 기반 Y2K 레트로 윈도우(픽셀 그리드) UI로 차별화했습니다.

---

## 2. 기능 및 구성

### 필수 기본 기능
- **회원가입 및 로그인 (Firebase Authentication + Cloud Firestore)**
  - 필수 입력 항목: **이메일 형식 ID**, **비밀번호(6자 이상)**, **이름**
  - `FirebaseAuth.instance.authStateChanges()` 스트림으로 로그인 상태를 실시간 감지합니다.
  - 회원가입 시 사용자 이름은 Auth `displayName` 및 Firestore `users/{uid}` 문서에 함께 저장됩니다.
- **비로그인(시크릿창) 접근 지원**
  - GitHub Pages 배포 환경 및 시크릿창에서도 정상 접속되며, 로그인 전 화면에서도 **앱 소개(`ABOUT_APP.TXT`)**를 열람할 수 있습니다.

### 자율 선택 기능 (3종 모두 구현)
1. **탐색 및 필터링 (`EXPLORE` 탭)**
   - 시/도 드롭다운 필터(`서울`, `경기`, `부산`, `대구`, `인천`, `광주`, `대전`, `제주`)
   - 측정소 키워드 실시간 검색
   - `숨점수↓(공기 좋은 순)` / `가나다순` 정렬 전환
2. **개인화 저장 (`BOOKMARK` 탭)**
   - 자주 확인하는 측정소를 즐겨찾기에 추가/삭제하고 `users/{uid}/bookmarks` 컬렉션에 저장합니다.
   - 하단 **BOOKMARK** 탭에서 내가 저장한 측정소만 모아볼 수 있습니다.
3. **사용자 기록 (한줄 메모 & 별점)**
   - 각 측정소별로 별점(1~5점)과 **한줄 숨결 일기**(예: `"오늘 한강 러닝 맑음!"`)를 작성·수정하고 `users/{uid}/notes` 컬렉션에 실시간 동기화합니다.

### 화면 및 기술 구성
| 구분 | 내용 |
| --- | --- |
| **AuthPage** | 이메일·비밀번호·이름 입력 로그인/회원가입 및 비로그인 앱 소개 진입 화면 |
| **HomePage (EXPLORE)** | 시/도 필터, 측정소 검색, 숨 점수 정렬, 실시간 대기질 카드 리스트 |
| **HomePage (BOOKMARK)** | Firebase에 저장된 즐겨찾기 측정소 및 작성된 메모 모아보기 |
| **AboutView (ABOUT)** | 서비스 소개, 숨 점수 계산 공식, 점수별 추천 활동 기준 안내 |
| **상태·백엔드** | Firebase Authentication, Cloud Firestore (`snapshots()` 실시간 반영) |
| **UI 디자인** | `CustomPainter` 모눈 그리드 배경, 하드 드롭 섀도우, 레트로 윈도우 타이틀바 |

---

## 3. 폴더 구조

빠른 구현과 유지보수의 단순화를 위해 단일 엔트리 구조로 구성했습니다.

```text
breath_score/
├── lib/
│   ├── main.dart              # 전체 UI, Y2K 테마, Auth/Firestore/API 로직
│   └── firebase_options.dart  # FlutterFire CLI로 생성된 Firebase 설정
├── web/
│   └── index.html
├── pubspec.yaml               # firebase_core, firebase_auth, cloud_firestore, http
└── README.md
```
---

## 5. 트러블 슈팅

개발 및 배포 과정에서 발생한 주요 이슈와 해결 과정입니다.

| # | 발생 이슈 | 원인 | 해결 방법 |
| :-: | :--- | :--- | :--- |
| **1** | **공공데이터포털 API `504 (Gateway Timeout)`** | `apis.data.go.kr` 서버 응답 지연 및 대량 요청(`numOfRows=100`)으로 시간 초과 발생 | 요청 개수를 `numOfRows=20`으로 축소하고 타임아웃을 `15초`로 상향. 서버 지연 시 앱이 멈추지 않도록 `SAMPLE MODE` 안내 배너 및 폴백(샘플 데이터) 예외 처리 구현 |
| **2** | **브라우저 CORS 정책 및 혼합 콘텐츠 차단** | GitHub Pages(HTTPS) 환경에서 공공데이터포털 API 직접 호출 시 브라우저 보안 정책에 의해 차단 | 엔드포인트를 `https://`로 호출하도록 통일하고, 차단 발생 시에도 로그인·북마크·메모 등 핵심 기능이 정상 동작하도록 예외 분기 처리 |
| **3** | **GitHub Pages 배포 후 하얀 화면(404)** | 기본 빌드 시 기준 경로가 루트(`/`)로 설정되어 서브 경로(`/breath_score/`)에서 JS·에셋 로드 실패 | `flutter build web --release --base-href "/breath_score/"` 옵션으로 경로를 맞춰 재빌드 후 `gh-pages` 브랜치로 배포 |
| **4** | **시크릿창에서 Firebase 로그인 실패** | Firebase Authentication 승인 도메인 목록에 `github.io` 도메인 누락 | Firebase Console → `Authentication` → `Settings` → `Authorized domains`에 `본인아이디.github.io` 추가 |

---

## 7. 회고

### 💡 배운 점
> 단순 구현을 넘어 **사용자 관점의 데이터 가공과 안정적인 예외 처리**의 중요성을 체감했습니다.

- **데이터 재가공의 힘:** 공공데이터 수치를 그대로 나열하는 대신 **‘숨 점수’**와 **활동 배지**라는 직관적 지표로 변환했을 때 서비스 전달력이 크게 높아진다는 것을 경험했습니다.
- **풀 플로우 실습:** Flutter Web 단일 파일 구조로 빠르게 MVP를 완성하면서 **Firebase Auth → Cloud Firestore 실시간 스트림 → GitHub Pages 배포**까지 전체 개발 사이클을 익힐 수 있었습니다.
- **방어적 설계:** 외부 API는 언제든 지연(`504`)되거나 브라우저 정책(CORS)에 막힐 수 있으므로, 폴백 데이터와 사용자 안내 배너 등 예외 처리 설계가 필수적임을 배웠습니다.

### 🚀 개선하고 싶은 부분
- [ ] **경량 프록시 서버 도입:** 브라우저 직접 호출의 CORS·504 제약을 근본적으로 해결하기 위해 Firebase Cloud Functions 또는 Cloudflare Workers 기반 프록시 서버 연동
- [ ] **한글 픽셀 폰트 적용:** `둥근모(DungGeunMo)` 등 한글 픽셀 웹폰트를 정식 적용해 Y2K 레트로 디자인 완성도 강화
- [ ] **숨결 일기 시각화:** Firestore에 누적된 일기·별점 기록을 날짜별·시간대별 그래프로 시각화하는 대시보드 기능 추가
