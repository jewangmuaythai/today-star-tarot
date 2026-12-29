# 오늘의 별 — 운세·타로·행운 번호 (독립 PWA)

피클 미니앱 《오늘의 별 — 운세·타로·행운 번호》를 **일반 브라우저·안드로이드 WebView/TWA**에서도 그대로 쓸 수 있도록 독립 PWA로 정리한 저장소입니다.
Google Play 스토어 2호 앱 출시용 TWA(Trusted Web Activity) 대상 주소입니다.

- 앱(라이브): https://jewangmuaythai.github.io/today-star-tarot/
- 개인정보처리방침: https://jewangmuaythai.github.io/today-star-tarot/privacy.html

## 이 저장소가 하는 일

| 파일 | 설명 |
|---|---|
| `index.html` | 앱 본체 (단일 HTML, 외부 CDN·스크립트·폰트 0건) |
| `manifest.webmanifest` | PWA 매니페스트 (앱 이름·아이콘·테마 색·standalone) |
| `sw.js` | 오프라인 캐시 서비스 워커 (`today-star-v1`) |
| `privacy.html` | 개인정보처리방침 (한국어 + English, 단일 HTML) |
| `icon-192.png` · `icon-512.png` · `icon-maskable-512.png` | 앱 아이콘 |
| `.nojekyll` | GitHub Pages에서 Jekyll 처리 없이 정적 파일 그대로 배포 |

## 주요 원칙

- **서버 통신 없음** — 생년월일·타로 기록·행운 번호는 기기의 `localStorage`에만 저장됩니다. 계정·로그인·광고·분석 도구가 없습니다.
- **오락·참고용 고지** — 첫 화면(온보딩·운세), 행운 번호 화면, 하단 푸터에 다음 문구를 표시합니다.
  - “본 앱의 운세·타로·행운 번호는 오락 및 참고용 콘텐츠이며, 미래·건강·투자·복권 당첨 등을 보장하지 않습니다.”
  - “생년월일·기록은 서버로 전송되지 않고 기기 내에만 저장됩니다.”
- **공개 연락처** — `Grand_Master@muaythai.or.kr` · `http://무에타이.com` (개인 주소·집 주소는 쓰지 않습니다.)

## 원본과의 관계

원본은 피클 미니앱 저장소의 `mini-apps/daily-fortune-tarot/index.html`이며, 그 파일은 수정하지 않았습니다.
이 저장소의 `index.html`은 원본 사본에 아래 패치만 더한 빌드 결과입니다.

1. `<head>`에 매니페스트·apple-touch-icon·앱 이름 메타 추가
2. 하단 푸터(`#app-footer`)와 안내 박스(`.notice-box`) CSS 추가
3. 온보딩·운세 화면에 `noticeBox()` 고지 박스 추가, 행운 번호 화면 고지 문구 교체
4. 서비스 워커 등록 코드 추가

## 운영

- 운영: 무에타이 제왕회관
- 갱신 시: `sw.js`의 `CACHE_NAME` 버전을 올리면 이용자 기기의 캐시가 새 파일로 바뀝니다.
- TWA(AAB) 패키징 시 `start_url`은 `https://jewangmuaythai.github.io/today-star-tarot/`,
  `assetlinks.json`은 `https://jewangmuaythai.github.io/.well-known/assetlinks.json`에 두어야 합니다(별도 `jewangmuaythai.github.io` 저장소).
