# 보드게임 마스터 가이드

보유 보드게임 규칙을 책장 넘기듯 보는 수첩 PWA입니다.

- 앱 주소: https://gree-4.github.io/bg-master-guide/
- 폰에 설치: 위 주소를 폰 브라우저(Chrome)로 연 뒤 메뉴 → **홈 화면에 추가**
  (아이폰은 Safari 공유 → 홈 화면에 추가)

## 파일

| 파일 | 역할 |
| --- | --- |
| `index.html` | 앱 본체 (표지·목차·검색·게임별 룰 페이지) |
| `games.js` | 게임 데이터 (보유 보드게임 목록 + 룰 요약) |
| `sw.js` | 오프라인 캐시 (한 번 열면 인터넷 없이도 열림) |
| `manifest.webmanifest` | 홈 화면 앱 이름·아이콘·색 |
| `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` | 앱 아이콘 |

## 고칠 때

`index.html`(화면)이나 `games.js`(내용)를 고친 뒤 `main` 브랜치에 푸시하면 1~2분 안에 반영됩니다.
`sw.js`의 `CACHE` 값을 올리면 폰에 저장된 옛 캐시가 새로 바뀝니다.
