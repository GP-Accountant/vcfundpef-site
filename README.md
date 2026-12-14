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
- 상담 문의 폼은 Formspree로 전송됩니다. `index.html`의 `FORMSPREE_FORM_ID`를 Formspree 폼 ID로 바꿉니다. 수신 이메일은 Formspree 계정에서 설정합니다.
- `privacy.html`의 대괄호 항목: 위탁 업체명, 국외 이전, 개인정보 보호책임자, 시행일.
- 커스텀 도메인 연결 시 저장소 루트에 `CNAME` 파일(도메인 한 줄)을 추가.
