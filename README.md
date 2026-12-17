# 레이블서울 (LABEL SEOUL) 홈페이지

`index.html`(페이지·스타일·스크립트 전부 포함)과 이미지 세 장 — 배경 `bg.jpg`, 아티스트 사진 `artist.jpg`, 공식 워드마크 `logo.png` — 으로 된 정적 웹사이트입니다. 외부 폰트·스크립트·이미지를 불러오지 않아서 인터넷 없이도, 어떤 무료 호스팅에서도 그대로 열립니다.

- **테마**: 올화이트(#FFFFFF) + 검정(#000000) 활자 · 1px 헤어라인 · 모서리 둥글기 0px 의 에디토리얼 스타일
- **구성**: 스플래시(흰 캔버스 + `bg.jpg` + 1px 로딩 바) → 허브(배경 `bg.jpg`) → `LABEL SEOUL` · `ARTIST` · `NOTICE` · `INFORMATION` · `SHOP`
- **언어**: 헤더 오른쪽 **KR / EN / JP** 버튼으로 한국어 · 영어 · 일본어를 바꿉니다. 화면의 모든 문구(메뉴·스플래시·소개·아티스트·발매·공지·문의 양식·푸터)가 한 번에 바뀌고, 고른 언어는 브라우저(`localStorage`)에 기억되며 주소는 바뀌지 않습니다. 처음 열면 한국어입니다.
- **이동 방식**: 주소(`#해시`)를 바꾸지 않고 화면만 바꾸는 방식이라, 앱 안의 미니앱 화면에서도 모든 버튼이 그대로 눌립니다.
- **외부 링크 없음**: 화면에서 나가는 외부 채널·SNS 버튼은 두지 않았습니다. 문의는 `labelseoul@naver.com` 한 곳으로 받습니다. 외부 폰트·스크립트·이미지도 불러오지 않습니다.
- **쇼핑 링크**: `SHOP` 화면에서 네이버 스마트스토어(`https://smartstore.naver.com/labelseoul`, 전자책·디지털 콘텐츠)와 마플샵(`https://marpple.shop/kr/labelseoul`, 의류·굿즈) 두 곳으로 새 탭(`target="_blank" rel="noopener noreferrer"`) 연결합니다.
- **모바일**: 아이폰 홈 인디케이터·안전 영역(`env(safe-area-inset-bottom)`)까지 여백 처리
- **문의 폼**: 보내기를 누르면 작성한 내용이 한 통의 문의문으로 정리되어 화면에 나타납니다. 그 내용을 길게 눌러 복사해 `labelseoul@naver.com` 으로 보내면 됩니다. (메일 앱을 자동으로 여는 방식이 아니라, 앱 안에서도 막히지 않습니다.)

---

## 1. 먼저 화면 확인하기

`index.html` 을 더블클릭하면 브라우저에서 바로 열립니다. (파일을 그대로 두고 쓰면 주소창이 `file://` 로 시작합니다. 실제 공개는 아래 2번부터.)

## 2. 배포하기 (무료, 5분)

세 가지 모두 무료이고 카드 등록이 필요 없습니다. **가장 빠른 것은 Netlify Drop** 입니다. `index.html`, `bg.jpg`, `artist.jpg`, `logo.png` 네 파일이 같은 폴더에 있어야 합니다.

### 방법 A — Netlify Drop (가장 간단)

1. <https://app.netlify.com/drop> 에 접속합니다.
2. 이 폴더(`index.html` 이 들어 있는 폴더)를 화면에 끌어다 놓습니다.
3. `https://이름.netlify.app` 주소가 바로 생깁니다. 사이트 이름은 Site settings → Change site name 에서 바꿀 수 있습니다.
4. 나중에 파일을 고쳤다면 Deploys 화면에 폴더를 다시 끌어다 놓으면 같은 주소로 업데이트됩니다.

### 방법 B — Cloudflare Pages (무료, 빠름)

1. <https://dash.cloudflare.com> → **Workers & Pages** → **Create** → **Pages** → **Upload assets**.
2. 프로젝트 이름을 정하고 폴더 안의 네 파일을 올린 뒤 **Deploy**.
3. `https://프로젝트이름.pages.dev` 주소가 생깁니다. 같은 화면에서 커스텀 도메인을 연결할 수 있습니다.

### 방법 C — GitHub Pages (코드 보관 + 공개)

1. GitHub에서 새 저장소(Public)를 만듭니다. 예: `label-seoul`.
2. 저장소 화면에서 **Add file → Upload files** 로 `index.html`, `bg.jpg`, `artist.jpg`, `logo.png` 네 파일을 올리고 **Commit**.
3. **Settings → Pages** → Source를 `Deploy from a branch`, Branch를 `main` / `/ (root)` 로 저장.
4. 1~2분 뒤 `https://아이디.github.io/label-seoul/` 에서 열립니다.
   - 저장소 이름을 `아이디.github.io` 로 만들었다면 `https://아이디.github.io/` 가 됩니다.

> 세 서비스 모두 HTTPS 인증서를 무료로 자동 발급합니다.

## 3. 도메인 연결 (.com / .co.kr)

도메인은 가비아, 후이즈, Namecheap, Cloudflare Registrar 등에서 1년에 1~2만 원대에 살 수 있습니다. `.co.kr` 도 같은 방식으로 연결됩니다.

### Netlify

1. **Domain management → Add a domain** 에서 산 도메인을 추가합니다.
2. 도메인을 산 곳(등록기관)의 DNS 관리 화면에서 아래 두 줄을 넣습니다.

   | 타입 | 이름 | 값 |
   |---|---|---|
   | A | `@` | `75.2.60.5` |
   | CNAME | `www` | `내사이트이름.netlify.app` |

3. Netlify 화면에서 **Verify DNS configuration** → **Provision certificate** (HTTPS).

### Cloudflare Pages

1. Pages 프로젝트 → **Custom domains → Set up a custom domain**.
2. Cloudflare로 도메인을 옮겼다면 안내에 따라 자동 설정됩니다. 외부 DNS라면:

   | 타입 | 이름 | 값 |
   |---|---|---|
   | CNAME | `@` (또는 `www`) | `프로젝트이름.pages.dev` |

   (루트 도메인은 CNAME을 못 넣는 곳이 많습니다. 그럴 때는 Cloudflare로 네임서버를 옮기는 것이 가장 깔끔합니다.)

### GitHub Pages

1. **Settings → Pages → Custom domain** 에 도메인을 먼저 입력하고 **Save**.
2. 등록기관 DNS에 아래를 넣습니다.

   | 타입 | 이름 | 값 |
   |---|---|---|
   | A | `@` | `185.199.108.153` |
   | A | `@` | `185.199.109.153` |
   | A | `@` | `185.199.110.153` |
   | A | `@` | `185.199.111.153` |
   | CNAME | `www` | `아이디.github.io` |

3. **Enforce HTTPS** 를 체크합니다.

> DNS는 보통 10분~24시간 안에 반영됩니다. 반영 전에는 접속이 안 될 수 있습니다.

## 4. 문의 폼 연결 (Formspree, 선택)

지금은 **보내기**를 누르면 문의 내용이 정리되어 화면에 나타나고, 방문자가 그 내용을 복사해 메일로 보냅니다. 방문자가 웹에서 바로 전송하게 하려면 Formspree를 붙입니다. (무료 플랜: 월 50건)

1. <https://formspree.io> 에서 가입 → **New form** → 받을 이메일 `labelseoul@naver.com` 입력.
2. 만들어진 폼 주소(`https://formspree.io/f/abcdwxyz`)를 복사합니다.
3. `index.html` 의 스크립트에서 `form.addEventListener('submit'` 부분을 찾아, `e.preventDefault();` 다음 줄에 아래를 넣습니다.

   ```js
   fetch('https://formspree.io/f/abcdwxyz', {
     method: 'POST',
     headers: { 'Accept': 'application/json' },
     body: new FormData(form)
   });
   ```

   (미니앱 화면에서는 외부 전송이 막혀 있어 정리·복사 방식만 동작합니다.)

## 5. 내용 바꾸기

`index.html` 안에서 아래를 찾으면 됩니다. (대부분 한글 문구를 그대로 검색)

| 무엇을 | 어디서 |
|---|---|
| 회사 소개·비전·미션 | `class="lead"`, `Vision`, `Mission` 근처 |
| 대표·설립일·유통사·주소 | `class="facts"` 안의 `facts__row` |
| 아티스트 소개 | `class="artist__bio"` |
| 발매 목록 | `class="disc"` 안의 `disc__item` (추가하려면 한 블록 복사) |
| 공지 | `class="notices"` 안의 `notice` |
| 이메일·주소 | `labelseoul@naver.com`, `테헤란로70길` |
| 메뉴 이름 | 허브의 `list__name`, 메뉴의 `menu__name` |
| 쇼핑 링크 | `id="view-shop"` 안의 `.rows` 링크 두 곳 (`smartstore.naver.com/labelseoul`, `marpple.shop/kr/labelseoul`) |
| 번역 문구 (KR/EN/JP) | 스크립트의 `var I18N = { ko: {…}, en: {…}, ja: {…} }` — 같은 키의 값을 세 언어 모두에서 바꿉니다 |
| 색·글자 크기 | 맨 위 `:root` 의 색상 값, `--pad` 여백 값 |

### 배경 이미지(`bg.jpg`) 바꾸기

지금은 보내주신 흰 캔버스 + 검은 `LABEL SEOUL` 이미지가 스플래시 배경과 허브 첫 화면에 들어가 있습니다.

1. 새 이미지를 `bg.jpg` 라는 이름으로 `index.html` 과 같은 폴더에 덮어 놓으면 코드는 고치지 않아도 됩니다.
2. 정사각형에 가까운 이미지가 가장 잘 맞습니다. 허브에서는 **잘라내지 않고** 원본 비율 그대로 보여 주므로, 로고가 잘리지 않습니다.
3. 허브 이미지 크기는 CSS `.hub__canvas img` 의 `max-width`(데스크톱)로 바꿉니다. 모바일은 화면 너비를 꽉 채웁니다.

### 아티스트 사진 바꾸기

지금은 `artist.jpg`(공식 흑백 프로필, 1200×1799)가 ARTIST 화면에 들어가 있습니다.

1. 새 사진을 `artist.jpg` 라는 이름으로 같은 폴더에 덮어 놓으면 됩니다.
2. 세로로 긴 인물 사진이 가장 잘 맞습니다(비율 4:5). 가로 폭이 1200px을 넘으면 그에 맞춰 줄여 두면 빠르게 열립니다.
3. 사진은 기본으로 위쪽을 기준으로 잘립니다(`object-position: top center`). 얼굴 위치가 어긋나면 CSS `.artist__photo` 에서 값을 `top center` · `center` · `top 20%` 처럼 바꿔 보세요.
4. 흑백 처리는 CSS `.artist__photo` 의 `filter: grayscale(1)` 입니다. 색을 살리려면 그 줄을 지우세요.

### 로고(워드마크) 바꾸기

공식 워드마크를 배경을 지운 `logo.png`(검은 글자, 1600×243)로 넣어 두었고, `LABEL SEOUL` 화면에서 씁니다.

1. 새 로고를 `logo.png` 라는 이름으로 같은 폴더에 덮어 놓으면 코드는 고치지 않아도 됩니다.
2. 가로로 긴 워드마크가 가장 잘 맞습니다. 배경이 투명한 PNG면 어디에나 깔끔하게 올라갑니다.
3. 크기는 CSS `.label__mark` 의 `width` 값으로 바꿉니다.

## 6. 확인 목록

- [ ] `index.html` 을 열어 흰 스플래시 → 허브 → 네 화면 이동 확인
- [ ] 스플래시는 화면 아무 곳이나 눌러도 넘어가고, 누르지 않아도 잠시 뒤 자동으로 넘어감
- [ ] 허브에서 `LABEL SEOUL` 배경 이미지가 잘리지 않고 보이는지 확인
- [ ] 오른쪽 위 `Index` 버튼으로 메뉴가 열리고 닫히는지 확인
- [ ] 휴대폰에서 문의 폼을 채워 보내기 → 정리된 문의문이 나오는지 확인
- [ ] 배포 주소에서 HTTPS 자물쇠 확인
- [ ] 원본 파일은 따로 백업해 두기 (호스팅 화면에서 직접 고치면 되돌리기 어렵습니다)

---

© 2026 LABEL SEOUL · 문의 labelseoul@naver.com
