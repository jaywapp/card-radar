# 카드레이더 (CardRadar)

> [!NOTE]
> 이 저장소는 더 이상 관리하지 않습니다. 내용은 그대로 볼 수 있지만, 수정이나 새 버전은 나오지 않습니다. (2026-12-28)

> 결제할 때 가장 유리한 카드를 바로 찾아주는 앱

[![Release](https://img.shields.io/github/v/release/jaywapp/card-radar)](https://github.com/jaywapp/card-radar/releases)
[![Flutter](https://img.shields.io/badge/Flutter-3.x-blue)](https://flutter.dev)

## 주요 기능

- 🏪 **카테고리별 추천** — 편의점, 카페, 식당, 주유소 등 8개 카테고리
- 💳 **내 카드 등록** — 보유 카드를 등록하면 맞춤 혜택 순위 제공
- 💰 **혜택 비교** — 캐시백/포인트 비율 기준 카드 내림차순 정렬
- 🔗 **바로 신청** — 혜택 좋은 카드 바로 신청 링크 연결

## 지원 카드 (19개)

| 카드사 | 카드명 |
|--------|--------|
| 신한카드 | Deep Dream, S-Line, Mr.Life |
| 현대카드 | ZERO, M, SHOPPING |
| KB국민카드 | 플렉스카드, 탄탄대로, 노리 1.5 |
| 삼성카드 | taptap, iD SIMPLE, 삼성카드 7 |
| 롯데카드 | DC PLUS, LIKIT |
| 우리카드 | 다통장카드, Da Big카드 |
| 하나카드 | 1Q카드, 모아 |
| NH농협카드 | 올원카드 올바른FLEX |

## 설치 방법

[Releases](https://github.com/jaywapp/card-radar/releases)에서 최신
`card-radar-<version>-release.apk`를 다운로드 후 설치

## 기술 스택

- **Flutter** 3.x
- **Riverpod** 2.x (상태 관리)
- **Hive CE** (로컬 저장소)
- **Go Router** (화면 전환)
- **GitHub Actions** (`main` 푸시 시 서명된 APK 자동 릴리스)
- **Supabase Edge Functions** (`제보`를 GitHub Issues에 안전하게 등록)

## 실행 방법

최초 로컬 실행 전, `lib/core/kftc_config.dart`가 없다면
`lib/core/kftc_config.dart.example`을 같은 디렉터리의 `kftc_config.dart`로 복사합니다.
기존 설정 파일은 덮어쓰지 않습니다. 설정 파일은 Git에서 제외됩니다.
예제는 `KFTC_CLIENT_ID`, `KFTC_CLIENT_SECRET`, `KFTC_REDIRECT_URI`의
`--dart-define` 값을 읽습니다. 미설정 상태에서도 로컬 분석·테스트를 실행할 수 있으며,
실제 카드 연동은 유효한 설정과 별도 연동 검증이 필요합니다.

```bash
flutter pub get
flutter run
```

## 빌드

```bash
flutter build apk --release
```

## 로드맵

- [ ] Supabase 연동 (실시간 혜택 DB)
- [ ] 네이버 지도 연동 (주변 업체 탐색)
- [ ] Play Store 배포
