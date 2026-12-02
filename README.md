# 사건은 어디로 가는가 · 공소청 기자단

2026년 10월 2일 검찰청 폐지로 바뀐 형사절차를, 사건 기록을 배달하며 배우는 웹게임입니다.
설치나 빌드 없이 파일을 올리기만 하면 됩니다.

## 들어 있는 파일

| 파일 | 하는 일 |
|---|---|
| `index.html` | 게임 전체 (그림·캐릭터·퀴즈 모두 이 파일 하나에 들어 있음) |
| `og-image.png` | 카카오톡·인스타 등에 링크를 붙였을 때 뜨는 미리보기 이미지 (1200×630) |
| `.nojekyll` | GitHub Pages가 파일을 그대로 올리게 하는 빈 파일 (없어도 동작함) |
| `README.md` | 지금 보고 있는 설명서 |

## 올리는 방법 (Git 설치 없이, 웹에서만)

1. **GitHub 로그인** — https://github.com 에서 가입 또는 로그인합니다.
2. **저장소 만들기** — 오른쪽 위 `+` → `New repository`
   - Repository name: `gongsocheong-game` (다른 이름도 되지만, 아래 6번에서 같은 이름을 써야 해요)
   - **Public** 선택 (무료 계정은 Public이어야 Pages가 열려요)
   - `Create repository` 클릭
3. **파일 올리기** — 새 저장소 화면의 `uploading an existing file` 링크를 누르고,
   압축을 푼 파일들을 끌어다 놓은 뒤 아래 `Commit changes` 클릭
   - Mac에서는 `.nojekyll`이 숨김 파일이라 안 보일 수 있어요. 빠져도 괜찮아요.
4. **사이트 켜기** — 저장소의 `Settings` → 왼쪽 `Pages`
   - Source: `Deploy from a branch`
   - Branch: `main` / `/ (root)` 선택 → `Save`
5. **주소 확인** — 1~3분 뒤 Pages 화면 위쪽에 주소가 뜹니다.
   `https://아이디.github.io/gongsocheong-game/`
6. **미리보기 이미지 주소 (이미 stbry0u0-wq로 넣어 둠, 아이디·저장소 이름이 바뀌면 고치기)** — 저장소에서 `index.html`을 열고 연필 아이콘(Edit)을 눌러,
   `YOUR-ID` 두 군데를 내 GitHub 아이디로 바꾼 뒤 `Commit changes`
   - 이걸 해야 링크를 공유할 때 미리보기 이미지가 떠요. 게임 자체는 안 바꿔도 동작해요.
   - 저장소 이름을 다르게 지었다면 `gongsocheong-game`도 같이 바꿔 주세요.

## 수정하고 싶을 때

- 새 `index.html`을 같은 방법(`Add file` → `Upload files`)으로 올리면 덮어써지고, 1~3분 뒤 사이트에 반영돼요.
- 바로 안 바뀌어 보이면 브라우저 새로고침(캐시) 문제일 수 있어요. 시크릿 창으로 확인해 보세요.

## 참고

- 글꼴은 Google Fonts(Gothic A1, Noto Sans KR)에서 불러와요. 인터넷이 연결돼 있으면 어디서든 똑같이 보여요.
- 사례는 이해를 돕기 위한 가상 사건이며, 내용은 2026년 12월 기준입니다.
- 출처: 국가법령정보센터 「형사소송법(2026.10.2 시행)」, 법률신문, 경향신문, 뉴스1, 뉴시스, 노컷뉴스, 대한민국 정책브리핑
