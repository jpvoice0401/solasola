# solasola.kr 검색엔진 등록 안내

이 안내는 solasola.kr / GitHub 저장소 jpvoice0401/solasola 전용입니다.
한 번에 한 단계씩 진행하세요. 화면이 다르면 표시되는 문구를 알려주세요.

## 적용한 설정

- 홈페이지 제목: 솔아문학예술관 | 박영근 시인 기념관
- 홈페이지 설명: 박영근 시인의 문학정신을 잇는 솔아문학예술관입니다. 전시와 공간, 문학 활동, 관람 정보를 만나보세요.
- 4개 HTML의 대표 주소(canonical), 수집 허용, Open Graph 및 공유 미리보기 정보
- 홈페이지의 WebSite / Organization 구조화 데이터
- robots.txt, sitemap.xml, GitHub Pages 정적 배포용 .nojekyll
- 기존 하위 페이지 제목·설명 유지. 설명이 없던 관람안내에는 해당 페이지의 기존 소개 문구 사용
- 디자인, 본문, CSS, JavaScript, GA4 G-LFYFL352B1 유지

## 먼저 배포 확인

1. https://solasola.kr/ 에 접속하여 브라우저 탭의 제목을 확인합니다.
2. https://solasola.kr/robots.txt 에 접속합니다. Sitemap 주소가 보이면 됩니다.
3. https://solasola.kr/sitemap.xml 에 접속합니다. 홈페이지와 소개 페이지 3개의 주소가 보이면 됩니다. XML 문서에 스타일 정보가 없다는 안내는 정상입니다.
4. 변경이 보이지 않으면 GitHub 저장소의 Actions 탭에서 최신 Pages 배포가 완료됐는지 확인합니다.

## Google 등록

1. https://search.google.com/search-console/ 에 접속합니다.
2. 사이트를 관리할 Google 계정으로 로그인합니다.
3. 처음 등록하는 경우의 시작 화면 또는 왼쪽 위 속성 선택 메뉴에서 속성 추가를 선택합니다.
4. URL 접두어를 선택하고 https://solasola.kr/ 를 입력한 뒤 계속을 누릅니다.
5. 소유권 확인 화면에서 HTML 태그 항목을 펼칩니다. 자동으로 인증되었다면 8번으로 이동합니다.
6. google-site-verification이 들어 있는 meta 태그 한 줄을 복사하여 이 대화에 보내주세요. 사이트에 삽입하고 배포하는 작업은 제가 처리할 수 있습니다. 비밀번호나 로그인 인증번호는 보내지 마세요.
7. 제가 반영 완료를 알리면 Google 화면에서 확인을 누릅니다. 인증 태그는 이후에도 삭제하지 않습니다.
8. 왼쪽 메뉴 Sitemaps를 선택합니다.
9. 새 사이트맵 추가 칸에 sitemap.xml을 입력하고 제출합니다. 주소 전체를 입력하는 화면이면 https://solasola.kr/sitemap.xml 을 입력합니다.
10. 상단 URL 검사 칸에 https://solasola.kr/ 를 입력합니다.
11. 아직 등록되지 않았다면 실제 URL 테스트를 실행하고, 색인을 생성할 수 있다는 결과가 나오면 색인 생성 요청을 누릅니다.
12. 나머지 HTML 3개도 필요하면 URL 검사에서 확인합니다. 사이트맵에도 이미 포함되어 있습니다.

## 네이버 등록

1. https://searchadvisor.naver.com/ 에 접속합니다.
2. 사이트를 관리할 네이버 계정으로 로그인합니다.
3. 웹마스터 도구를 선택합니다.
4. 사이트 등록 입력란에 https://solasola.kr 을 입력하고 추가합니다.
5. 사이트 소유확인에서 HTML 태그 방식을 선택합니다.
6. naver-site-verification이 들어 있는 meta 태그 한 줄을 복사하여 이 대화에 보내주세요. 제가 홈페이지에 삽입하고 배포할 수 있습니다.
7. 반영 완료 후 네이버 화면에서 소유확인을 누릅니다. 화면에서 요구하는 보안문자는 직접 입력합니다.
8. 사이트 목록에서 https://solasola.kr 을 선택합니다.
9. 요청 → 사이트맵 제출로 이동합니다.
10. https://solasola.kr/sitemap.xml 을 입력하고 확인 또는 제출을 누릅니다.
11. 요청 → 웹 페이지 수집으로 이동합니다.
12. 홈페이지 주소 https://solasola.kr/ 를 입력하고 수집을 요청합니다. 화면에 도메인이 이미 고정되어 있으면 경로 / 를 입력합니다.
13. 검증 → robots.txt에서 수집 가능 여부를 확인합니다. 화면 이름은 서비스 업데이트에 따라 달라질 수 있습니다.

## 등록 후 알아둘 점

- 등록·수집 요청이 검색결과 노출이나 순위를 보장하지는 않습니다. 검색엔진이 처리한 뒤 각 도구의 색인·수집 보고서에서 확인합니다.
- 검색결과의 제목·설명은 검색엔진이 검색어와 본문에 따라 다르게 표시할 수 있습니다.
- 소유확인 태그는 계정에서 발급받아야 하므로 아직 사이트에 임의의 값을 넣지 않았습니다.
- 이 사이트의 #poet, #archive 등은 JavaScript로 바뀌는 같은 문서의 화면입니다. 사이트맵에는 별도의 실제 HTML 주소 4개만 포함했습니다. 각 화면을 독립된 검색결과로 확실하게 제공하려면 별도 HTML 주소를 만드는 추가 작업이 필요합니다.
- RSS는 이번 사이트에 생성하지 않았습니다. 네이버에는 준비된 사이트맵을 제출하면 됩니다.
- 새 HTML 페이지가 생기면 해당 페이지의 제목·설명·대표 주소를 지정하고 sitemap.xml에도 추가합니다.

## 공식 도움말

- Google 소유권 확인: https://support.google.com/webmasters/answer/9008080?hl=ko
- Google URL 검사: https://support.google.com/webmasters/answer/9012289?hl=ko
- Google 사이트맵: https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap?hl=ko
- 네이버 사이트 등록 및 소유확인: https://searchadvisor.naver.com/guide/faq-start-register
- 네이버 사이트맵: https://searchadvisor.naver.com/guide/request-feed
- GitHub Pages: https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site
