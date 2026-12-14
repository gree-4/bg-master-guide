# 보드게임 마스터 가이드

보유 보드게임 316종의 규칙을 책장 넘기듯 보는 수첩 PWA입니다.

- **앱 주소: https://gree-4.github.io/bg-master-guide/**
- 폰에 설치: 위 주소를 폰 Chrome으로 열고 주소창 오른쪽 ⋮ → **홈 화면에 추가**(또는 앱 설치)

## 파일

| 파일 | 역할 |
| --- | --- |
| `index.html` | 앱 본체 (표지·목차·검색·게임별 룰 페이지) |
| `games.js` | 게임 데이터 316종 (보유 목록 + 룰 요약) |
| `sw.js` | 오프라인 캐시 (한 번 열면 인터넷 없이도 열림) |
| `manifest.webmanifest` | 홈 화면 앱 이름·아이콘·색 |
| `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` | 앱 아이콘 |

## ⚠ 고칠 때 알아 둘 것

- 이 저장소의 GitHub Pages는 **`gh-pages` 브랜치**에서 배포됩니다(설정에서 자동으로 켜짐).
  `main`과 `gh-pages` 두 브랜치에 같은 파일이 들어 있고, **실제로 앱에 반영되는 것은 `gh-pages`** 입니다.
- 그래서 파일을 고칠 때는 두 브랜치 모두에 올려야 합니다:
  ```bash
  git checkout main && git add -A && git commit -m "..." && git push origin main
  git checkout gh-pages && git merge main && git push origin gh-pages
  ```
  (또는 Settings → Pages → Source를 `main` / `(root)`로 바꾸고 `gh-pages` 브랜치를 지우면 `main` 하나만 관리하면 됩니다.)
- `sw.js`의 `CACHE = 'book-memo-v2'` 값을 `v3`, `v4`처럼 올려 주세요. 올리지 않으면 이미 설치한 폰이 옛 캐시를 계속 씁니다.
- `games.js`는 데이터가 한 줄짜리 JS 배열(`var BG_GAMES = [...]`)입니다. 전체 목록 시트에서 만든 파일이므로 직접 손으로 고치기보다 원본 정리 과정을 거치는 편이 안전합니다.
