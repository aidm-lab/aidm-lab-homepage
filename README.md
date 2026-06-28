# AiDM Lab Homepage

**AiDM Lab**  
**Artificial Intelligence & Decision Making Laboratory, Kwangwoon University**

GitHub Pages에 바로 배포할 수 있는 **Hugo 기반 연구실 홈페이지 스타터**입니다. 외부 테마나 Git submodule에 의존하지 않도록 레이아웃, CSS, 콘텐츠 구조를 모두 포함했습니다. 테마 하나 설치하려다 저장소가 괴생명체가 되는 사태를 피하기 위한 선택입니다.

## 포함된 페이지

- Home: 연구실 소개, 연구 분야, 대표 프로젝트, 최신 소식, 참여 안내
- Research: 연구 주제별 설명
- Projects: 진행/완료 프로젝트
- Publications: 논문/학회/저널 목록
- People: PI, 학생, 졸업생
- News: 공지와 연구실 소식
- Join: 대학원생/인턴 지원 안내
- Contact: 위치, 이메일, 미팅 안내
- About: 연구실 미션과 운영 방식

## 빠른 실행

압축을 푼 뒤 프로젝트 폴더로 이동합니다.

```bash
cd aidm-lab-homepage
hugo server -D
```

브라우저에서 터미널에 표시되는 주소, 보통 아래 주소로 접속합니다.

```text
http://localhost:1313/
```

## 배포 설명서

처음부터 GitHub Pages에 올리는 순서는 [`RUNBOOK_GITHUB_PAGES.md`](RUNBOOK_GITHUB_PAGES.md)를 보세요.

## 자주 수정하는 파일

| 바꾸고 싶은 것 | 파일 |
|---|---|
| 사이트명, 이메일, 메뉴 | `hugo.toml` |
| 메인 화면 문구/통계/연구 분야 | `content/_index.md` |
| 연구 분야 페이지 | `content/research/*.md` |
| 사람 추가 | `content/people/*.md` |
| 논문 추가 | `content/publications/*.md` |
| 프로젝트 추가 | `content/projects/*.md` |
| 공지 추가 | `content/news/*.md` |
| 색상/레이아웃 | `static/css/style.css` |
| GitHub Pages 자동 배포 | `.github/workflows/hugo.yml` |

## 로컬에서 새 콘텐츠 만들기

```bash
# 새 소식
hugo new content news/2026-07-new-paper.md

# 새 논문
hugo new content publications/2026-my-paper.md

# 새 구성원
hugo new content people/hong-gildong.md
```

생성된 파일의 `draft: true`를 `draft: false`로 바꾸면 배포에 포함됩니다.

## 공개 전 꼭 바꿀 것

- `hugo.toml`의 `contact_email`, `address`, `github`, `scholar`
- `content/people/`의 placeholder 구성원
- `content/publications/`의 `[Sample]` 논문
- `content/projects/`의 샘플 프로젝트
- `content/contact.md`의 이메일과 주소

샘플 데이터를 그대로 올리면 가짜 연구실이 하나 더 생깁니다. 인터넷은 이미 충분히 혼란스럽습니다.
