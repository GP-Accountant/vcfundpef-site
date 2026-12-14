# VC·FUND·PEF 사업부 홈페이지

GitHub Pages로 게시되는 정적 사이트입니다.

## 파일 구성

- `index.html` 홈페이지
- `privacy.html` 개인정보처리방침
- `columns/index.html` 칼럼 목록
- `columns/_template.html` 칼럼 페이지 틀
- `sitemap.xml`, `robots.txt` 검색엔진용
- `PUBLISHING.md` 칼럼 게시 절차

## 공개 전 바꿔야 할 값

- `SITE_URL_PLACEHOLDER` → 실제 도메인 (예: `vc.samdoacc.com`). 모든 파일에서 일괄 변경.
- `FORMSPREE_FORM_ID` (`index.html`) → Formspree에서 만든 폼 ID.
- `privacy.html`의 대괄호 항목: 위탁 업체명, 국외 이전, 개인정보 보호책임자, 시행일.
- 커스텀 도메인 연결 시 저장소 루트에 `CNAME` 파일(도메인 한 줄)을 추가.
