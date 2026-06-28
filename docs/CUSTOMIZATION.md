# AiDM Lab 홈페이지 커스터마이징 메모

## 1. 사이트 기본 정보 바꾸기

`hugo.toml`에서 아래 값을 수정합니다.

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

## 2. 색상 바꾸기

`static/css/style.css`의 `:root` 영역에서 아래 변수들을 수정합니다.

```css
--primary: #2454d6;
--accent: #00a884;
```

## 3. 메뉴 바꾸기

`hugo.toml`의 `[[menu.main]]` 블록을 수정합니다.

예를 들어 `Projects` 메뉴를 없애고 싶으면 해당 블록을 삭제합니다.

```toml
[[menu.main]]
  name = "Projects"
  url = "/projects/"
  weight = 30
```

## 4. 로고 바꾸기

현재는 텍스트 로고입니다. 실제 이미지 로고를 쓰려면 `layouts/partials/header.html`에서 `.brand-mark` 부분을 이미지 태그로 바꾸면 됩니다.

예:

```html
<img src="{{ "uploads/logo.svg" | relURL }}" alt="AiDM Lab logo" class="brand-logo">
```

그리고 `static/uploads/logo.svg` 파일을 추가합니다.

## 5. favicon 바꾸기

현재 favicon은 `static/favicon.svg`입니다. 직접 만든 로고 SVG로 교체하면 됩니다.

## 6. 샘플 데이터 삭제 또는 교체

다음 폴더의 샘플 Markdown 파일을 실제 내용으로 교체합니다.

- `content/people/`
- `content/publications/`
- `content/projects/`
- `content/news/`

사람, 논문, 프로젝트 샘플을 그대로 공개하면 “논문이 존재하지 않는 연구실”이라는 굉장히 현대적인 예술작품이 됩니다.
