# AiDM Lab 홈페이지 GitHub Pages 배포 실행 가이드

이 문서는 `aidm-lab-homepage-hugo.zip` 파일을 받은 뒤, 완전히 빈 상태에서 **AiDM Lab 홈페이지를 내 컴퓨터에서 확인하고 GitHub Pages에 올리는 전체 순서**를 설명합니다.

대상 홈페이지 이름은 다음으로 반영되어 있습니다.

```text
AiDM Lab
Artificial Intelligence & Decision Making Laboratory, Kwangwoon University
```

기본 흐름은 다음입니다.

1. ZIP 파일을 내 컴퓨터의 작업 폴더에 압축 해제한다.
2. Hugo로 로컬 미리보기를 실행한다.
3. placeholder 정보를 실제 연구실 정보로 바꾼다.
4. GitHub에 새 repository를 만든다.
5. 코드를 GitHub repository에 업로드한다.
6. GitHub Pages 배포 방식을 GitHub Actions로 설정한다.
7. 최종 URL로 접속한다.

---

## 0. 최종적으로 접속하게 될 주소

GitHub Pages 주소는 repository 이름에 따라 달라집니다.

### 방식 A: Project Page, 추천

repository 이름을 예를 들어 `aidm-lab-homepage`로 만들면 최종 주소는 보통 아래처럼 됩니다.

```text
https://<GitHub아이디>.github.io/aidm-lab-homepage/
```

예시:

```text
https://kw-aidm-lab.github.io/aidm-lab-homepage/
```

### 방식 B: User 또는 Organization Page

repository 이름을 정확히 `<GitHub아이디>.github.io`로 만들면 최종 주소는 아래처럼 짧아집니다.

```text
https://<GitHub아이디>.github.io/
```

예시:

```text
https://kw-aidm-lab.github.io/
```

처음이면 **방식 A**가 더 안전합니다. 괜히 repository 이름 규칙 하나 틀려서 404와 대화하는 시간을 줄일 수 있습니다.

---

## 1. 준비물 설치

### 1.1 GitHub 계정

아래 주소에서 GitHub 계정에 로그인합니다.

```text
https://github.com/
```

계정이 없다면 새로 만듭니다.

### 1.2 Git 설치

Git이 설치되어 있는지 확인합니다.

```bash
git --version
```

버전이 나오면 설치되어 있는 것입니다.

설치되어 있지 않다면 아래 주소에서 설치합니다.

```text
https://git-scm.com/downloads
```

Windows에서는 설치 중 대부분 기본값으로 넘기면 됩니다. 단, 터미널에서 `git` 명령을 사용할 수 있도록 PATH 옵션은 기본 권장값을 유지하세요.

### 1.3 Hugo Extended 설치

로컬에서 홈페이지를 미리 보려면 Hugo가 필요합니다.

확인 명령:

```bash
hugo version
```

설치되어 있지 않다면 아래 공식 문서를 따라 설치합니다.

```text
https://gohugo.io/installation/
```

주의할 점:

- 가능하면 **Hugo Extended** 버전을 설치하세요.
- GitHub Actions 배포에서는 workflow가 Hugo를 자동 설치합니다.
- 즉, 로컬 미리보기를 안 할 거라면 내 컴퓨터에 Hugo가 없어도 GitHub 배포 자체는 가능합니다.
- 그래도 로컬 확인 없이 바로 배포하는 건 눈 감고 논문 제출 버튼 누르는 것과 비슷합니다.

### 1.4 코드 편집기

추천:

```text
https://code.visualstudio.com/
```

VS Code, Cursor, Sublime Text, Notepad++ 등 아무거나 써도 됩니다.

---

## 2. ZIP 파일을 어디에 압축 풀어야 하나

작업 폴더는 **영문 경로 + 공백 없는 폴더명**을 추천합니다.

좋은 예:

```text
C:\Users\<사용자이름>\Documents\aidm-lab-homepage
C:\Users\<사용자이름>\Desktop\aidm-lab-homepage
/Users/<사용자이름>/Documents/aidm-lab-homepage
~/Documents/aidm-lab-homepage
```

피하는 게 좋은 예:

```text
C:\Users\<사용자이름>\Downloads\새 폴더 (3)\최종진짜최종\homepage
C:\Users\<사용자이름>\OneDrive\바탕 화면\연구실 홈페이지 최종
```

한국어 경로도 대체로 동작하지만, Git/Hugo/터미널에서 불필요한 문제를 만들 수 있습니다. 컴퓨터는 인간의 언어 감수성이 없습니다. 그냥 영어 폴더명을 쓰는 편이 편합니다.

---

## 3. 압축 풀기

### 3.1 Windows에서 압축 풀기

1. 다운로드한 ZIP 파일을 찾습니다.

   보통 위치:

   ```text
   C:\Users\<사용자이름>\Downloads\aidm-lab-homepage-hugo.zip
   ```

2. ZIP 파일을 `Documents` 또는 `Desktop`으로 옮깁니다.

   추천 위치:

   ```text
   C:\Users\<사용자이름>\Documents\
   ```

3. ZIP 파일을 마우스 오른쪽 클릭합니다.

4. `Extract All...` 또는 `압축 풀기`를 누릅니다.

5. 압축 해제 위치를 아래처럼 지정합니다.

   ```text
   C:\Users\<사용자이름>\Documents\aidm-lab-homepage
   ```

6. 압축을 풀고 폴더를 엽니다.

7. 폴더 안에 아래 파일들이 보이면 정상입니다.

   ```text
   hugo.toml
   README.md
   RUNBOOK_GITHUB_PAGES.md
   content/
   layouts/
   static/
   .github/
   ```

만약 압축을 풀었더니 아래처럼 폴더가 한 겹 더 생겼다면:

```text
aidm-lab-homepage/
  lab-homepage-hugo-aidm/
    hugo.toml
```

`hugo.toml`이 들어 있는 안쪽 폴더가 진짜 프로젝트 폴더입니다. 그 폴더 이름을 `aidm-lab-homepage`로 바꾸면 됩니다.

### 3.2 macOS에서 압축 풀기

Finder에서 ZIP 파일을 더블 클릭해도 됩니다.

터미널로 하려면:

```bash
cd ~/Documents
unzip ~/Downloads/aidm-lab-homepage-hugo.zip
cd aidm-lab-homepage
```

### 3.3 Linux에서 압축 풀기

```bash
cd ~/Documents
unzip ~/Downloads/aidm-lab-homepage-hugo.zip
cd aidm-lab-homepage
```

---

## 4. 프로젝트 폴더 열기

VS Code를 쓴다면 터미널에서:

```bash
cd ~/Documents/aidm-lab-homepage
code .
```

Windows에서 `code .`가 안 되면:

1. VS Code 실행
2. `File` → `Open Folder...`
3. `aidm-lab-homepage` 폴더 선택
4. `hugo.toml` 파일이 바로 보이는지 확인

중요합니다. `hugo.toml`이 보이지 않는 바깥 폴더를 열면 안 됩니다. 그러면 컴퓨터도, 인간도, Hugo도 다 같이 길을 잃습니다.

---

## 5. 로컬 미리보기 실행

프로젝트 폴더에서 터미널을 엽니다.

현재 위치에 `hugo.toml`이 있는지 확인합니다.

```bash
ls
```

Windows PowerShell에서는:

```powershell
dir
```

아래 파일이 보이면 정상입니다.

```text
hugo.toml
README.md
content
layouts
static
```

그다음 실행합니다.

```bash
hugo server -D
```

성공하면 터미널에 다음과 비슷한 문장이 나옵니다.

```text
Web Server is available at http://localhost:1313/
```

브라우저에서 아래 주소로 접속합니다.

```text
http://localhost:1313/
```

홈페이지가 보이면 정상입니다.

서버를 끄려면 터미널에서:

```text
Ctrl + C
```

---

## 6. 가장 먼저 수정해야 하는 파일

공개 전에 최소한 아래 파일은 수정해야 합니다.

```text
hugo.toml
content/_index.md
content/contact.md
content/people/
content/publications/
content/projects/
```

---

## 7. `hugo.toml` 수정

`hugo.toml`은 사이트 전체 설정 파일입니다.

현재 기본값은 다음처럼 되어 있습니다.

```toml
title = "AiDM Lab"

[params]
  description = "AiDM Lab, Artificial Intelligence & Decision Making Laboratory at Kwangwoon University, studies intelligent systems for data-driven learning, reasoning, and decision making."
  institute = "Kwangwoon University"
  department = "Artificial Intelligence & Decision Making Laboratory"
  contact_email = "your-email@kw.ac.kr"
  address = "Room TBD, Kwangwoon University, Seoul, Republic of Korea"
  github = "https://github.com/your-lab"
```

실제 정보로 바꿉니다.

예시:

```toml
[params]
  contact_email = "professor-or-lab-email@kw.ac.kr"
  address = "Room 000, Building Name, Kwangwoon University, Seoul, Republic of Korea"
  github = "https://github.com/aidm-lab"

[params.social]
  github = "https://github.com/aidm-lab"
  scholar = "https://scholar.google.com/citations?user=YOUR_ID"
  email = "mailto:professor-or-lab-email@kw.ac.kr"
```

`baseURL`은 그대로 둬도 됩니다.

```toml
baseURL = "https://example.org/"
```

GitHub Actions가 배포할 때 실제 GitHub Pages 주소를 자동으로 넣도록 설정해 두었습니다. 경로 하나 틀려서 CSS가 사라지는 고전적 참사를 줄이기 위한 장치입니다.

---

## 8. 메인 화면 수정

메인 화면 파일:

```text
content/_index.md
```

주로 바꿀 부분:

```yaml
hero:
  eyebrow: "Artificial Intelligence · Decision Making · Kwangwoon University"
  title: "AI로 더 나은 의사결정을 연구합니다."
  subtitle: "AiDM Lab은 ... 연구실입니다."
```

통계 부분:

```yaml
stats:
  - value: "4"
    label: "Research Areas"
  - value: "TBD"
    label: "Members"
  - value: "TBD"
    label: "Publications"
  - value: "TBD"
    label: "Projects"
```

구성원 수, 논문 수, 프로젝트 수가 정해지면 `TBD`를 숫자로 바꾸면 됩니다.

연구 분야 카드:

```yaml
focus_areas:
  - icon: "AI"
    title: "Artificial Intelligence"
    text: "..."
```

---

## 9. 구성원 수정

구성원 폴더:

```text
content/people/
```

현재 placeholder 파일들이 들어 있습니다.

```text
principal-investigator.md
phd-student.md
ms-student.md
research-intern.md
alumnus.md
```

### 9.1 PI 정보 수정

파일:

```text
content/people/principal-investigator.md
```

수정 예시:

```yaml
---
title: "Professor Name"
role: "Principal Investigator"
group: "Principal Investigator"
weight: 10
initials: "PN"
email: "professor@kw.ac.kr"
interests:
  - Artificial Intelligence
  - Decision Making
  - Trustworthy AI
links:
  - label: "Google Scholar"
    url: "https://scholar.google.com/citations?user=YOUR_ID"
  - label: "Lab GitHub"
    url: "https://github.com/aidm-lab"
---
```

아래 본문에는 bio를 씁니다.

```markdown
Professor Name is ...
```

### 9.2 학생 추가

기존 파일을 복사해서 만듭니다.

macOS/Linux:

```bash
cp content/people/ms-student.md content/people/hong-gildong.md
```

Windows PowerShell:

```powershell
Copy-Item content/people/ms-student.md content/people/hong-gildong.md
```

그다음 `hong-gildong.md`를 열고 이름, role, email, interests를 수정합니다.

### 9.3 구성원 정렬 순서

각 사람 파일의 `weight` 값이 작을수록 먼저 나옵니다.

추천:

```text
PI: 10
PhD Students: 20~29
MS Students: 30~39
Research Interns: 40~49
Alumni: 80~99
```

### 9.4 구성원을 임시로 숨기기

파일 안에서:

```yaml
draft: true
```

으로 바꾸면 배포에서 제외됩니다.

---

## 10. 논문 수정

논문 폴더:

```text
content/publications/
```

현재 샘플 파일:

```text
2026-sample-decision-ai.md
2026-sample-efficient-ai.md
2025-sample-explainable-ai.md
```

실제 공개 전에는 `[Sample]` 제목을 실제 논문으로 바꾸거나 파일을 삭제하세요.

새 논문 추가:

```bash
hugo new content publications/2026-my-paper-title.md
```

예시:

```yaml
---
title: "Your Paper Title"
date: 2026-07-01
draft: false
year: 2026
venue: "Conference or Journal Name"
authors:
  - "Author One"
  - "Author Two"
tags:
  - Artificial Intelligence
  - Decision Making
links:
  - label: "PDF"
    url: "https://example.org/paper.pdf"
  - label: "Code"
    url: "https://github.com/aidm-lab/paper-code"
featured: true
---

논문 요약을 2~4문장으로 작성합니다.
```

`featured: true`로 설정한 논문은 메인 화면에도 표시됩니다.

---

## 11. 프로젝트 수정

프로젝트 폴더:

```text
content/projects/
```

현재 샘플 프로젝트:

```text
decision-support-platform.md
efficient-ai-systems.md
trustworthy-ai-evaluation.md
```

새 프로젝트 추가:

```bash
hugo new content projects/my-project.md
```

예시:

```yaml
---
title: "Project Title"
date: 2026-04-01
draft: false
status: "Ongoing"
period: "2026–2028"
funding: "Funding Agency or Internal"
featured: true
summary: "짧은 프로젝트 설명입니다."
tags:
  - Decision Making
  - AI Systems
members:
  - "Student Name"
  - "Professor Name"
---

프로젝트 설명을 작성합니다.
```

`featured: true`이면 메인 화면 대표 프로젝트에 표시됩니다.

---

## 12. News 추가

뉴스 폴더:

```text
content/news/
```

새 소식 추가:

```bash
hugo new content news/2026-07-new-paper.md
```

예시:

```yaml
---
title: "논문이 게재되었습니다"
date: 2026-07-01
draft: false
tags:
  - Publication
---

AiDM Lab의 새 논문이 게재되었습니다.
```

날짜가 최신인 글이 먼저 보입니다.

---

## 13. 로컬 빌드 확인

미리보기만 할 때는:

```bash
hugo server -D
```

실제 빌드가 되는지 확인하려면:

```bash
hugo --gc --minify
```

성공하면 `public/` 폴더가 생깁니다.

```text
public/
```

`public/` 폴더는 GitHub에 직접 올릴 필요가 없습니다. GitHub Actions가 알아서 만듭니다. 굳이 사람이 중복 노동을 할 이유가 하나 줄었습니다.

---

## 14. GitHub repository 만들기

브라우저에서 아래 주소로 이동합니다.

```text
https://github.com/new
```

아래처럼 설정합니다.

```text
Repository name: aidm-lab-homepage
Description: AiDM Lab homepage
Visibility: Public 또는 Private
Initialize this repository with: 체크하지 않음
```

중요:

- `Add a README file` 체크하지 마세요.
- `.gitignore` 추가하지 마세요.
- `License` 추가하지 마세요.

이미 프로젝트 안에 README와 `.gitignore`가 있습니다. 중복으로 만들면 처음 push할 때 충돌이 날 수 있습니다. Git은 작은 실수에도 인간에게 교육적 고통을 줍니다.

repository를 만들면 GitHub가 아래 같은 주소를 보여줍니다.

```text
https://github.com/<GitHub아이디>/aidm-lab-homepage.git
```

이 주소를 잠시 복사해 둡니다.

---

## 15. GitHub에 코드 업로드하기

프로젝트 폴더에서 터미널을 엽니다.

현재 위치 확인:

```bash
pwd
```

Windows PowerShell:

```powershell
Get-Location
```

현재 폴더 안에 `hugo.toml`이 있어야 합니다.

그다음 아래 명령을 순서대로 실행합니다.

```bash
git init
git add .
git commit -m "Initial AiDM Lab homepage"
git branch -M main
git remote add origin https://github.com/<GitHub아이디>/aidm-lab-homepage.git
git push -u origin main
```

`<GitHub아이디>`는 실제 본인 GitHub ID로 바꿔야 합니다.

예시:

```bash
git remote add origin https://github.com/kw-aidm-lab/aidm-lab-homepage.git
```

### 15.1 GitHub 로그인 창이 뜨는 경우

정상입니다. 브라우저 로그인 또는 GitHub 인증을 진행하면 됩니다.

### 15.2 `remote origin already exists` 오류

이미 origin이 등록된 상태입니다. 아래처럼 확인합니다.

```bash
git remote -v
```

잘못된 주소라면:

```bash
git remote remove origin
git remote add origin https://github.com/<GitHub아이디>/aidm-lab-homepage.git
```

다시 push합니다.

```bash
git push -u origin main
```

---

## 16. GitHub Pages 설정하기

브라우저에서 repository 페이지로 갑니다.

```text
https://github.com/<GitHub아이디>/aidm-lab-homepage
```

예시:

```text
https://github.com/kw-aidm-lab/aidm-lab-homepage
```

그다음:

1. 상단 메뉴에서 `Settings` 클릭
2. 왼쪽 메뉴에서 `Pages` 클릭
3. `Build and deployment` 섹션 찾기
4. `Source`를 `GitHub Actions`로 선택

직접 주소로 들어가려면:

```text
https://github.com/<GitHub아이디>/aidm-lab-homepage/settings/pages
```

예시:

```text
https://github.com/kw-aidm-lab/aidm-lab-homepage/settings/pages
```

---

## 17. GitHub Actions 배포 확인

브라우저에서 repository의 Actions 탭으로 갑니다.

```text
https://github.com/<GitHub아이디>/aidm-lab-homepage/actions
```

예시:

```text
https://github.com/kw-aidm-lab/aidm-lab-homepage/actions
```

`Deploy Hugo site to Pages` workflow가 실행됩니다.

상태 의미:

```text
Yellow circle: 실행 중
Green check: 성공
Red X: 실패
```

성공하면 GitHub Pages가 배포됩니다.

---

## 18. 최종 홈페이지 접속

Project Page 방식이면:

```text
https://<GitHub아이디>.github.io/aidm-lab-homepage/
```

예시:

```text
https://kw-aidm-lab.github.io/aidm-lab-homepage/
```

User/Organization Page 방식이면:

```text
https://<GitHub아이디>.github.io/
```

처음 배포 직후에는 몇 분 정도 404가 보일 수 있습니다. 몇 분 뒤 새로고침하세요. 세상은 빠른 척하지만 CDN은 가끔 명상합니다.

---

## 19. 이후 수정하고 다시 배포하는 방법

파일을 수정한 뒤:

```bash
git status
git add .
git commit -m "Update AiDM Lab content"
git push
```

push하면 GitHub Actions가 자동으로 다시 배포합니다.

배포 상태 확인:

```text
https://github.com/<GitHub아이디>/aidm-lab-homepage/actions
```

---

## 20. 자주 생기는 문제

### 20.1 홈페이지가 404로 보임

확인할 것:

1. GitHub Actions가 성공했는지 확인
2. Settings → Pages에서 Source가 GitHub Actions인지 확인
3. 최종 주소가 맞는지 확인
4. repository 이름이 주소에 포함되는지 확인

Project Page 주소는 반드시 repository 이름이 들어갑니다.

```text
https://<GitHub아이디>.github.io/aidm-lab-homepage/
```

### 20.2 CSS가 깨져서 글자만 보임

이 프로젝트는 GitHub Actions에서 baseURL을 자동 설정하므로 보통 문제가 없습니다.

그래도 깨진다면:

1. GitHub Actions가 최신 commit으로 성공했는지 확인
2. 브라우저 캐시 새로고침: `Ctrl + F5`
3. `hugo.toml`에서 메뉴 URL이나 static 경로를 임의로 바꾸지 않았는지 확인

### 20.3 새 글을 추가했는데 안 보임

Markdown 파일 front matter에서 확인:

```yaml
draft: false
```

`draft: true`면 배포 사이트에는 안 보입니다.

### 20.4 Git push가 안 됨

자주 있는 원인:

- GitHub 로그인이 안 됨
- remote 주소가 틀림
- repository를 README 포함해서 만들어 충돌 발생
- branch 이름이 `main`이 아님

확인 명령:

```bash
git remote -v
git branch
```

### 20.5 Actions가 실패함

Actions 탭에서 실패한 workflow를 클릭합니다.

```text
Deploy Hugo site to Pages → build → 실패한 step 클릭
```

자주 있는 원인:

- Markdown front matter 문법 오류
- `hugo.toml` TOML 문법 오류
- 따옴표 누락
- 들여쓰기 오류

YAML/TOML은 작은 따옴표 하나에도 무너집니다. 인간 문명보다 예민합니다.

---

## 21. 공개 전 체크리스트

배포 전 아래를 확인하세요.

- [ ] `hugo.toml`의 이메일을 실제 이메일로 바꿈
- [ ] `hugo.toml`의 GitHub 링크를 실제 주소로 바꿈
- [ ] `content/contact.md`의 이메일/주소를 실제 정보로 바꿈
- [ ] `content/people/` placeholder 이름을 실제 구성원으로 바꿈
- [ ] `content/publications/`의 `[Sample]` 논문을 삭제하거나 실제 논문으로 교체
- [ ] `content/projects/`의 샘플 프로젝트를 실제 프로젝트로 교체
- [ ] `content/news/`의 샘플 세미나 글을 삭제하거나 실제 공지로 교체
- [ ] 메인 화면 `TBD` 숫자를 실제 값으로 바꿈
- [ ] 모바일 화면에서 메뉴가 열리는지 확인
- [ ] 최종 URL에서 CSS와 이미지가 정상 표시되는지 확인

---

## 22. 폴더 구조 요약

```text
aidm-lab-homepage/
├── .github/
│   └── workflows/
│       └── hugo.yml              # GitHub Pages 자동 배포 설정
├── archetypes/                   # hugo new 템플릿
├── content/                      # 실제 홈페이지 내용
│   ├── _index.md                 # 메인 화면
│   ├── about.md                  # About 페이지
│   ├── contact.md                # Contact 페이지
│   ├── join.md                   # Join 페이지
│   ├── news/                     # 소식
│   ├── people/                   # 구성원
│   ├── projects/                 # 프로젝트
│   ├── publications/             # 논문
│   └── research/                 # 연구 분야
├── layouts/                      # HTML 템플릿
├── static/                       # CSS, JS, favicon, 업로드 파일
│   ├── css/style.css
│   ├── js/main.js
│   └── favicon.svg
├── docs/
│   └── CUSTOMIZATION.md          # 커스터마이징 메모
├── hugo.toml                     # 사이트 설정
├── README.md
└── RUNBOOK_GITHUB_PAGES.md
```

---

## 23. 가장 짧은 전체 명령 요약

이미 Git, Hugo가 설치되어 있고 GitHub repository를 만들었다면:

```bash
cd ~/Documents
unzip ~/Downloads/aidm-lab-homepage-hugo.zip
cd aidm-lab-homepage
hugo server -D
```

브라우저:

```text
http://localhost:1313/
```

GitHub 업로드:

```bash
git init
git add .
git commit -m "Initial AiDM Lab homepage"
git branch -M main
git remote add origin https://github.com/<GitHub아이디>/aidm-lab-homepage.git
git push -u origin main
```

GitHub Pages 설정:

```text
https://github.com/<GitHub아이디>/aidm-lab-homepage/settings/pages
```

Actions 확인:

```text
https://github.com/<GitHub아이디>/aidm-lab-homepage/actions
```

최종 접속:

```text
https://<GitHub아이디>.github.io/aidm-lab-homepage/
```
