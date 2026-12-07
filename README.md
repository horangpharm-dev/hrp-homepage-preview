# 호랑팜 홈페이지 (www.horangpharm.co.kr)

GitHub Pages 배포본. 원본 작업 폴더는 `~/Downloads/홈페이지_카피비교`(final.html)이고, 거기서 복사해 온다(final.html → index.html, 링크 `./final.html` → `./index.html`).

- `index.html` 홈 · `privacy.html` 개인정보처리방침 · `404.html` 없는 경로(옛 주문 사이트 경로 `/Contents/*`·`/Common/*`·`*.asp`는 order.horangpharm.co.kr 로 되돌림)
- `CNAME` www.horangpharm.co.kr (bare 는 GitHub 가 www 로 301) · `robots.txt` · `sitemap.xml` · `assets/og-image.png` 공유 이미지 1200×630
- 신청 폼 전송은 Supabase 엣지 함수 `homepage-inquiry`(서울 프로젝트, `homepage.inquiry` 표 + 슬랙 알림). 2026-12-07부터 유입 경로(직전 페이지 주소·처음 들어온 주소·머문 시간)를 함께 보낸다 — `index.html`·`privacy.html` 머리의 `hp:entry` 조각이 sessionStorage 에 적어 둔 것. 탭에서 처음 한 번 적고, 같은 탭이라도 다른 사이트를 거쳐 다시 들어오거나 꼬리표(`utm_source`) 붙은 다른 주소로 들어오면 그 경로로 바꿔 적는다(새로고침·뒤로가기·홈페이지 안 이동은 그대로). 수집 항목이 바뀌면 `privacy.html` 1·2절도 같이 고친다.
- 방문 통계는 네이버 애널리틱스(계정 horangpharm, 발급 ID 2009a5afb1a4760 · 2026-12-07). 스크립트는 두 페이지의 `</body>` 바로 앞, 처리방침 7절.
- 2026-12-07 현재 원본 작업 폴더가 없어 이 저장소의 `index.html` 을 직접 고쳤다. 오시는 길 카카오맵은 카카오디벨로퍼스에 등록된 도메인에서만 뜬다.
- 2026-10-29 공개. 상단 주황 띠(주문 사이트 주소 안내)는 당일 뗐다가 10-30 다시 올림. 한 달쯤 뒤 뗀다.
