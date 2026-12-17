# 칼럼 게시 절차

이 문서는 칼럼을 사이트에 추가하는 방법입니다. 예약 작업(월·수·금)이 이 절차를 따릅니다.

## 0. 검색어 원칙

- 칼럼마다 실제로 검색창에 입력할 만한 **핵심 검색어** 1개를 정합니다. (예: `개인투자조합 소득공제`, `동업기업 과세특례 신고`, `투자조합 회계감사`)
- `{{TITLE}}`은 핵심 검색어로 **시작**합니다. 형식: `<핵심 검색어를 포함한 주제> — <구체적 내용>`. 전체 40자 안팎.
- `{{SUMMARY}}`의 첫 문장도 핵심 검색어로 시작합니다.
- 본문 첫 문단에 핵심 검색어를 한 번 자연스럽게 넣습니다.
- 같은 검색어를 억지로 반복하지 않고, "최고", "1위" 같은 과장 표현은 쓰지 않습니다.
- PR 본문에 핵심 검색어를 적습니다.

## 1. 칼럼 파일 만들기

- `columns/_template.html`을 복사해 `columns/<SLUG>.html`로 저장합니다.
  - `<SLUG>`: `YYYY-MM-DD-영문-키워드` 형식, 소문자와 하이픈만 사용 (예: `2026-12-16-venture-fund-year-end-closing`)
- 템플릿의 자리표시자를 모두 바꿉니다.
  - `{{TITLE}}` 제목
  - `{{SUMMARY}}` 목록·검색 결과용 요약 (2~3줄, 큰따옴표 사용 금지)
  - `{{CATEGORY}}` 분야: `VC` / `FUND(투자조합)` / `PEF` 중 하나
  - `{{SLUG}}` 위에서 정한 SLUG
  - `{{DATE}}` `YYYY-MM-DD`
  - `{{DATE_KO}}` `YYYY. M. D.` (예: `2026. 12. 16.`)
  - `{{BODY_HTML}}` 본문 HTML. `<h2>`, `<h3>`, `<p>`, `<ul>`, `<ol>`, `<table>`만 사용. 칼럼 페이지에는 '참고 출처' 항목을 넣지 않습니다(확인한 출처는 PR 본문에만 적습니다).
- 완성된 파일에 `{{`가 남아 있으면 안 됩니다.

## 2. 목록 갱신

각 파일의 표시(마커) 사이만 고칩니다. 마커 줄 자체는 지우지 않습니다.

**카드 형식** (아래 두 곳에 같은 카드를 씀, 경로만 다름)

```html
<a href="columns/<SLUG>.html" style="border: 1px solid #D5DEEC; border-radius: 6px; padding: 28px; display: flex; flex-direction: column; gap: 12px; color: #13233F">
<span style="font-size: 13px; font-weight: 700; color: #2F5D9F"><CATEGORY></span>
<h3 style="margin: 0; font-size: 19px; line-height: 1.5; font-weight: 700"><TITLE></h3>
<p style="margin: 0; font-size: 15px; line-height: 1.75; color: #3A4A63"><SUMMARY></p>
<span style="font-size: 13px; color: #5A6B85"><DATE_KO></span>
</a>
```

- `index.html`의 `<!-- LATEST-COLUMNS:START -->` ~ `END` 사이: 새 카드를 맨 위에 넣고 **최근 3개만** 남깁니다. 링크는 `columns/<SLUG>.html`.
- `columns/index.html`의 `<!-- COLUMN-LIST:START -->` ~ `END` 사이: 새 카드를 맨 위에 넣고 **모두 유지**합니다. 링크는 `<SLUG>.html`.
- 두 곳 모두 "첫 칼럼을 준비하고 있습니다." 안내 칸이 있으면 지웁니다.
- `sitemap.xml`의 `<!-- COLUMN-URLS:START -->` 바로 아래에 `<url><loc>https://fundcpa.co.kr/columns/<SLUG>.html</loc><lastmod><DATE></lastmod></url>` 한 줄을 추가합니다.
- `rss.xml`의 `<!-- RSS-ITEMS:START -->` 바로 아래에 새 `<item>`을 맨 위로 추가합니다. 기존 항목과 같은 형식으로 `<title>`, `<link>`·`<guid isPermaLink="true">`(칼럼 전체 주소), `<category>`, `<description>`(요약), `<pubDate>`(RFC 822 형식, 예: `Wed, 16 Dec 2026 07:30:00 +0900`)를 씁니다. 제목·요약의 `&`, `<`, `>`는 `&amp;`, `&lt;`, `&gt;`로 바꿉니다. 항목은 최근 20개까지만 남깁니다.

## 3. 올리기

- 새 브랜치 `column/<SLUG>`에 커밋하고, `main` 브랜치로 Pull Request를 엽니다.
- PR 제목: `[칼럼] <TITLE>`
- PR 본문: 요약, 검토가 필요한 부분(해석이 갈리는 쟁점 등), 참고 출처.
- **main에 직접 올리거나 PR을 직접 병합하지 않습니다.** 담당 회계사가 검토 후 병합하면 사이트에 게시됩니다.
