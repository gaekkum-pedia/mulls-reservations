# MULLS 통합 예약관리 — GitHub Pages 배포 정보 (2026-12-25)

- 라이브 URL: https://gaekkum-pedia.github.io/mulls-reservations/
  - 리뷰 룰렛: https://gaekkum-pedia.github.io/mulls-reservations/roulette/ (`?store=yn` 우뮬 연남 · `?store=hh` 우뮬 혜화 · `?store=ml` 뮬 연남)
  - 협찬 대시보드: https://gaekkum-pedia.github.io/mulls-reservations/sponsors/
- 저장소: https://github.com/gaekkum-pedia/mulls-reservations (Public · GitHub Pages `main` / `(root)` · Enforce HTTPS)
- 공개 파일은 정적 HTML 3개뿐이며, 예약·협찬 데이터는 모두 비밀번호 `123123` AES-GCM 암호문(`ENC_PAYLOAD`)으로 들어 있음.
  - `index.html`, `roulette/index.html`, `sponsors/index.html`

## 매회 갱신(배포) 방법
1. `python3 work/build_mulls_site.py` → `work/netlify-mulls-reservations/` 아래 `index.html`, `roulette/index.html`, `sponsors/index.html` 갱신
2. `GITHUB_PAGES_TOKEN="$GITHUB_PAGES_TOKEN" python3 work/gh-pages/push_site.py mulls-reservations work/netlify-mulls-reservations "예약 갱신 YYYY-MM-DD HH:MM KST"`
   - 토큰: vault named secret `GITHUB_PAGES_TOKEN` (gaekkum-pedia fine-grained PAT — `gaekkum-shorts`, `mulls-reservations` 두 저장소 Contents read/write, 2027-03-25 만료). 스크립트는 환경변수 이름으로만 읽으므로 값은 노출되지 않음.
   - 이 환경의 `git`/`gh` CLI 는 GitHub 미연결로 막혀 있어 GitHub REST API(Git Data API)로 커밋한다.
   - 변경 없는 파일은 건너뛰고, 저장소에만 있는 파일은 지운다. (`*.zip`, `index.html.payload.json` 은 올리지 않음)
3. 확인 (Pages 반영까지 보통 30~60초):
   - `curl -s "https://gaekkum-pedia.github.io/mulls-reservations/?v=$(date +%s)" | grep -q ENC_PAYLOAD`
   - `curl -s -o /dev/null -w "%{http_code}" "https://gaekkum-pedia.github.io/mulls-reservations/roulette/?store=yn"` → `200`

## 이전 Netlify 사이트 (참고)
- `https://mulls-reservations.netlify.app/` — 2026-12-25 무료 크레딧 소진으로 새 배포가 막혀 읽기 전용으로만 남음(16:18 KST 데이터). 이후 갱신은 위 GitHub Pages 로만 됨.
- 예전에 인쇄한 룰렛 QR 이 `mulls-reservations.netlify.app` 주소라면 새 주소로 다시 만들기 필요.
