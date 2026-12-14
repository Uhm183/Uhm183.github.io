# 남기택 교수 연구실 홈페이지

[al-folio](https://github.com/alshedivat/al-folio) 템플릿으로 만든 연구실 홈페이지입니다.
GitHub Pages 로 **무료**로 운영됩니다.

> 지금 들어 있는 내용(이름, 논문, 구성원, 소식 등)은 **모두 예시**입니다. `[대괄호]` 와 `(예시)` 가 붙은 부분을 실제 정보로 바꿔 주세요.

---

## 1. 처음 한 번만: 인터넷에 올리기

준비물: GitHub 계정, [GitHub Desktop](https://desktop.github.com/) 프로그램 (무료)

1. **GitHub 가입** — https://github.com 에서 가입합니다. 정한 아이디(예: `namlab`)가 주소가 됩니다.
2. **GitHub Desktop 설치 후 로그인** — 설치하고 방금 만든 계정으로 로그인합니다.
3. **폴더 등록** — GitHub Desktop 메뉴 `File → Add local repository…` → 이 폴더(`labsite`)를 선택합니다.
   "This directory does not appear to be a Git repository" 라고 나오면 파란 글씨 **create a repository** 를 누르고, 그대로 **Create repository** 를 누릅니다.
4. **올리기** — 위쪽 **Publish repository** 버튼을 누릅니다.
   - Name: **`내아이디.github.io`** (예: `namlab.github.io`) 로 적습니다. ← 이 이름이어야 주소가 깔끔해집니다.
   - **Keep this code private 체크를 해제**합니다. (무료 계정은 공개 저장소만 Pages 가 됩니다)
   - **Publish repository** 클릭.
5. **자동 빌드 권한 주기** — github.com 에서 방금 만든 저장소로 가서
   `Settings → Actions → General → Workflow permissions` 에서 **Read and write permissions** 선택 → **Save**.
6. **빌드 실행** — 저장소 위쪽 **Actions** 탭 → 왼쪽 **Deploy site** → 오른쪽 **Run workflow** → **Run workflow**.
   3~5분 정도 기다리면 초록색 체크 ✅ 가 뜹니다.
7. **Pages 켜기** — `Settings → Pages` 에서
   Source: **Deploy from a branch**, Branch: **gh-pages** / **(root)** → **Save**.
8. 1~2분 뒤 **`https://내아이디.github.io`** 로 접속하면 홈페이지가 보입니다. 🎉

9. 마지막으로 `_config.yml` 파일의 `url:` 줄에 있는 `YOUR-GITHUB-ID` 를 내 아이디로 바꿔 주세요. (아래 "내용 수정하기" 방법대로)

> 저장소 이름을 `내아이디.github.io` 가 아닌 다른 이름(예: `lab`)으로 만들었다면, `_config.yml` 의 `baseurl:` 을 `baseurl: /lab` 으로 바꿔야 합니다.

---

## 2. 내용 수정하기 (가장 쉬운 방법: 웹에서 바로)

1. github.com 의 내 저장소에서 고칠 파일을 클릭합니다.
2. 오른쪽 위 **연필 아이콘(✏️ Edit)** 을 누릅니다.
3. 내용을 고친 뒤 **Commit changes…** → **Commit changes** 를 누릅니다.
4. 3~5분 뒤 홈페이지에 자동으로 반영됩니다. (Actions 탭에서 진행 상황 확인 가능)

사진 올리기: 폴더(예: `assets/img/members`)로 들어가서 **Add file → Upload files** 로 끌어다 놓습니다.

### 어떤 파일을 고치면 되나요?

| 바꾸고 싶은 것 | 고칠 파일 |
| --- | --- |
| 사이트 제목, 교수님 이름 | `_config.yml` (맨 위 `title`, `first_name`) |
| 홈 화면 소개글, 소속, 사무실 위치 | `_pages/about.md` |
| 교수님 사진 | `assets/img/prof_pic.jpg` 를 같은 이름의 사진으로 덮어쓰기 |
| 연구 분야 | `_pages/research.md` |
| 구성원 (추가/삭제) | `_data/members.yml` (+ 사진은 `assets/img/members/`) |
| 논문 | `_bibliography/papers.bib` |
| 소식 | `_news` 폴더 (파일 하나 = 소식 하나, 기존 파일 복사해서 날짜/내용 변경) |
| 연락처 페이지 | `_pages/contact.md` |
| 홈 아래 아이콘(이메일, Google Scholar) | `_data/socials.yml` |

### 자주 하는 실수

- `.yml` 파일은 **들여쓰기(앞 띄어쓰기)** 가 중요합니다. 위 줄과 칸을 똑같이 맞추세요. 탭(Tab) 키 대신 스페이스를 쓰세요.
- 값에 `:` 이나 `[ ]` 가 들어가면 `"큰따옴표"` 로 감싸 주세요.
- 고친 뒤 홈페이지가 안 바뀌면 **Actions** 탭에서 빨간 ❌ 가 있는지 확인하세요. 빨간색이면 방금 고친 부분의 오타를 확인하면 됩니다.

### 논문 쉽게 추가하기

1. Google Scholar 에서 논문 아래 **인용(")** → **BibTeX** 클릭
2. 나온 글 전체를 복사해서 `_bibliography/papers.bib` 맨 아래에 붙여넣기
3. 홈 화면 "대표 논문"에 보이게 하려면 그 안에 `selected = {true},` 한 줄 추가

---

## (선택) 내 컴퓨터에서 미리 보기

Docker 가 설치되어 있다면 이 폴더에서 `docker compose up` 을 실행하고 http://localhost:8080 에 접속하면 됩니다. 몰라도 운영에는 전혀 지장 없습니다.

---

Theme: [al-folio](https://github.com/alshedivat/al-folio) (MIT License)
