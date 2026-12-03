# 브라보 커피차 홈페이지 (GitHub Pages)

- **실제 배포 주소**: https://diastar99.github.io/coffee-menu/about/
- **원본 사이트 폴더**: `work/bravo-homepage/site/`
- **배포 사본**: `work/coffee-menu/about/` (저장소 `diastar99/coffee-menu`, main 브랜치 → GitHub Pages 자동 배포)
- **동기화**: `./sync.sh` (site/ → coffee-menu/about/, URL 치환 포함)
- **대기 저장소**: `diastar99/bravo-crew-v10` (같은 페이지 사본 + README. Pages가 켜지면 독립 주소로 쓸 수 있음)

## 왜 coffee-menu 하위 경로인가
`gh repo create diastar99/diastar99.github.io` 및 새 저장소의 Pages 활성화(POST /repos/{r}/pages)가
현재 Pickle GitHub 연결 권한(Administration·Workflows 없음)에서 403으로 거부됨.
이미 Pages가 켜져 있는 `coffee-menu` 저장소의 `/about/` 하위 경로로 배포함.
기존 메뉴판 `index.html`은 손대지 않음(파일 추가만).

## 더 깔끔한 주소로 옮기려면 (사용자 1회 작업)
1. GitHub 저장소 Settings → Pages 활성화(또는 Pickle GitHub 앱에서 저장소 생성/관리 권한 추가)
2. `site/`의 canonical·og:url·JSON-LD URL을 새 주소로 바꾸고 `sync.sh` 실행
3. 새 저장소에 push

## 파일
- `index.html` — 전체 페이지(인라인 CSS, 외부 의존 없음)
- `img/` — 웹폰트 없이 쓰는 최적화 사진(webp)과 로고·파비콘
- `robots.txt` — 전체 허용(검색·AI 크롤러 명시), 사이트맵 안내
- `sitemap.xml`, `llms.txt`, `404.html`, `.nojekyll`

## 바뀌면 함께 고쳐야 하는 값
연락처 010-8528-1782 / 이메일 bravo1782@naver.com / 계좌 하나은행 869-910011-52805 /
메뉴 가격(3,000·3,500·4,000원) / 출장비·보증금·출력물 단가 — `index.html`과 `llms.txt` 두 곳.
