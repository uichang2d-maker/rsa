# RSA ASCII 체험 — 웹 호스팅 안내

이 압축파일에는 `index.html` (원본: `rsa_four_pages.html`)이 들어 있습니다.  
아래 방법 중 하나를 따라 웹사이트를 공개 URL로 배포할 수 있습니다.

## A. GitHub Pages (간단, 무료)
1. GitHub 계정 생성/로그인.
2. 새 저장소(repository)를 만듭니다. 예: `rsa-ascii-site`
3. 로컬에서 파일 업로드 또는 GitHub 웹 UI에서 `index.html` 업로드.
4. 저장소의 **Settings > Pages**로 이동합니다.
   - Branch를 `main` (또는 `master`)로, 폴더를 `/ (root)`로 설정한 뒤 저장합니다.
5. 잠시 후 `https://<your-username>.github.io/<repository-name>/` 형태의 URL로 사이트가 열립니다.

> 참고: GitHub Pages가 활성화되기까지 몇 분 소요될 수 있습니다.

## B. Netlify (드래그앤드롭으로 배포)
1. https://app.netlify.com 사이트에 가입/로그인.
2. 사이트 대시보드에서 "New site from Git" 또는 "Upload" (드래그앤드롭) 선택.
3. `index.html` 파일(또는 이 폴더)을 업로드하면 즉시 공개 URL이 생성됩니다.

## C. Vercel (빠른 배포)
1. https://vercel.com 에 가입/로그인.
2. "New Project"에서 GitHub 저장소를 연결하거나, 로컬에서 `vercel` CLI를 사용해 배포.
3. 자동으로 배포된 공개 URL을 받습니다.

## D. 로컬 테스트
- 파일을 더블클릭해 브라우저에서 열어도 동작합니다.
- 또는 간단한 HTTP 서버로 테스트:
  - Python3: `python -m http.server 8000` (현재 폴더에서 실행)
  - 브라우저에서 `http://localhost:8000` 접속

---

원본 파일: `rsa_four_pages.html`. (업로드된 파일을 수정 없이 `index.html`로 복사했습니다.)

필요하시면 제가 GitHub 저장소에 들어갈 `README.md`, `index.html` 외 추가 파일(예: LICENSE, .nojekyll)도 만들어 드리고, 깃에 올리는 데 필요한 `git` 명령어 예시를 포함해 드리겠습니다.
