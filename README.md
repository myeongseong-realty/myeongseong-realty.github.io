# 명성공인중개사사무소 홈페이지

게시 주소: <https://myeongseong-realty.github.io/> (GitHub Pages, `main` 브랜치 루트)

정적 웹사이트입니다. 외부 CDN·스크립트 없이 `index.html` 한 파일로 동작합니다.

## 파일

| 파일 | 설명 |
| --- | --- |
| `index.html` | 홈페이지 본문 (HTML·CSS·아이콘 SVG·구조화 데이터 모두 포함) |
| `og-image.png` | 카카오톡·문자 공유 시 보이는 미리보기 이미지 (1200×630) |
| `robots.txt` | 검색로봇 수집 규칙 + 사이트맵 위치 |
| `sitemap.xml` | 네이버 서치어드바이저·구글 서치콘솔 제출용 사이트맵 |
| `preview-desktop.png` | PC 화면 전체 캡처 (1440px) |
| `preview-desktop-top.png` | PC 첫 화면 캡처 |
| `preview-mobile.png` | 모바일 화면 전체 캡처 (390px, 2배 해상도) |
| `preview-mobile-top.png` | 모바일 첫 화면 캡처 |

## 게시 전에 바꿔야 할 것

1. **도메인 주소 — GitHub Pages 주소로 반영 완료**
   - `index.html`의 `<link rel="canonical">`, `og:url`, `og:image`, JSON-LD `url`
   - `robots.txt`의 `Sitemap:` 줄
   - `sitemap.xml`의 `<loc>`
   - 나중에 개인 도메인(예: `myungsung-realty.co.kr`)을 연결하면 이 네 곳을 함께 바꿉니다.
2. **푸터 표기 항목**
   - 대표자 성명(성동윤), 중개사무소 등록번호(41131-2019-00001)는 `index.html` 푸터 및 JSON-LD에 반영되어 있습니다.
   - 사업자등록번호는 아직 미발급이라 푸터에서 생략했습니다. 발급 후 `.legal` 목록에 항목을 추가하면 됩니다.
3. **영업시간** — 월–토 08:30–19:00, 일요일·주말 상담 가능으로 정리되어 있습니다
   - 표시 위치: 히어로 카드 `영업시간` 행, `#visit` 섹션 `영업시간` 항목, JSON-LD `openingHoursSpecification`·`description`
   - 운영 시간이 바뀌면 세 곳을 함께 고칠 것 (JSON-LD는 `opens`/`closes` 값)
4. **추천 매물 3개 카드** — 사진(`.thumb`), 태그, 제목, 면적·가격·층 항목을 실제 매물로 교체하고
   `예시` 배지, `등록 예정` 표시, "실제 매물이 아닌 화면 구성 예시입니다" 안내문을 지웁니다.
5. **지도** — 지도 그림은 위치 안내용으로 직접 그린 약도입니다. 실제 지도를 넣으려면 카카오맵·네이버지도
   "지도 퍼가기(iframe)" 코드를 `.map-panel` 안에 넣으면 됩니다. (현재는 외부 요청이 없는 상태를 유지)

## 무료 호스팅 예시

- **GitHub Pages**: 저장소에 폴더를 올리고 Settings → Pages → Branch를 `main` / `root`로 지정
- **Netlify Drop**: <https://app.netlify.com/drop> 에 폴더를 끌어다 놓으면 바로 주소가 생김
- **Cloudflare Pages**, **Vercel** 도 같은 방식으로 폴더 업로드만 하면 됩니다.

호스팅 주소가 정해지면 위 1번의 도메인 값을 그 주소로 바꿔 주세요.

## 검색 등록

1. **네이버 서치어드바이저** (<https://searchadvisor.naver.com>) → 사이트 등록 → 소유 확인
   (HTML 파일 업로드 또는 `<meta name="naver-site-verification">` 태그 추가) → 요청 > 사이트맵 제출에
   `sitemap.xml` 주소 입력
2. **구글 서치콘솔** (<https://search.google.com/search-console>) → URL 접두어 방식으로 등록 → 소유 확인 →
   Sitemaps에 `sitemap.xml` 제출
3. **카카오맵·네이버 플레이스에 사무소 등록**을 해 두면 지도 앱에서 상호·전화·영업시간이 함께 노출됩니다.
   (현재 카카오맵 바로가기는 좌표로만 표시됩니다.)

## 미리보기 다시 만들기

```bash
python3 -m http.server 8765        # 이 폴더에서 실행
# 브라우저에서 http://127.0.0.1:8765 접속해 확인
```
