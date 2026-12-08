# 로직 헌터 홈페이지 (GitHub Pages)

공개 저장소 `kalbulim.github.io` 에 이 폴더 내용을 그대로 올리면 `https://kalbulim.github.io/` 로 열려요.
(게임 저장소는 비공개라 무료 GitHub Pages 를 못 씀 → 홈페이지만 따로 공개 저장소)

| 파일 | 내용 |
|---|---|
| `index.html` | 소개 (게임 화면 2장, 문의 메일) |
| `privacy.html` | 개인정보처리방침 (구글 「앱 게시」·스토어 등록에 필요) |
| `delete-account.html` | 계정 삭제 안내 (구글 플레이가 요구하는 웹 삭제 요청 주소) |
| `admin/index.html` | 관리 페이지 (관리자 구글 계정만 쓸 수 있음, 검색에 안 나오게 noindex) |
| `style.css` · `img/` | 공통 모양 · 아이콘·화면 |

## 올리기 전에
- 운영자 박태균 · 문의 logichunter.help@gmail.com (세 페이지 모두 넣어 둠)
- 게임 화면을 새로 찍으려면: `HD=2 sh godot/tests/shot.sh site/img/s1.png --lang=ko --save=user://shot_ko1.json --fresh` → jpg 로 줄이기

## 구글 「앱 게시」 (Google Auth Platform)
1. **브랜딩**
   - 앱 홈페이지: `https://kalbulim.github.io/`
   - 개인정보처리방침: `https://kalbulim.github.io/privacy.html`
   - 승인된 도메인: `kalbulim.github.io`, `supabase.co`
   - 로고는 올리지 않기 (올리면 브랜드 심사가 붙음)
2. **도메인 소유 확인**: [Google Search Console](https://search.google.com/search-console) → 속성 추가 → URL 접두어 `https://kalbulim.github.io/` → 「HTML 파일」 방식으로 받은 파일을 이 폴더에 넣고 올린 뒤 확인
3. **대상 → 앱 게시** → 프로덕션

## Supabase
- **Authentication → URL Configuration → Redirect URLs** 에 `https://kalbulim.github.io/**` 추가 (관리 페이지 로그인)
