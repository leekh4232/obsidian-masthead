# Masthead

A light and dark theme for Obsidian that opens every note like a magazine article: a large title, a standfirst and a byline, next to a deep navy sidebar.

This is an unofficial theme made by an individual. It is not affiliated with or endorsed by Obsidian.

![Masthead in light mode](./images/masthead-light.png)

![Masthead in dark mode](./images/masthead-dark.png)

[한국어 설명](#한국어)

## Features

- The file name becomes the title. In reading view the `description` property is shown as large text under it, and the other properties follow in one line
- The left sidebar and the code blocks keep the same dark colors in light and dark mode
- Callouts use three colors: red for warnings and errors, green for success, blue for everything else
- Follows your font and font size settings
- Loads nothing from the network

## Install

Requires Obsidian 1.6.2 or later.

1. Download `manifest.json` and `theme.css` from the latest release of this repository.
2. Put both files in `.obsidian/themes/Masthead/` inside your vault.
3. Select **Masthead** under **Settings → Appearance → Themes**.

## Title and properties

Turn on **Show inline title** under **Settings → Appearance** to see the title. The names of `description`, `date`, `updated` and `tags` are hidden in reading view. All names are shown while editing.

```yaml
---
description: One or two sentences about the note.
date: 2026-05-02
tags:
  - walking
---
```

## Fonts

No font files are included. The theme only names fonts and uses the first one installed on your device, then falls back to system fonts.

- Interface: Pretendard
- Text: Noto Sans KR
- Code: D2Coding

You can choose other fonts under **Settings → Appearance**.

## Reading controls

The companion plugin [Masthead Controls](https://github.com/leekh4232/obsidian-masthead-controls) adds buttons for note width, text size and light or dark mode at the top of each note. The theme works without it.

## Customize

Colors are CSS variables that start with `--mh-`, listed at the top of `theme.css`. Override them in a CSS snippet:

```css
.theme-light {
  --mh-accent: #0f7b5f;
  --mh-accent-hsl: 164, 78%, 27%;
}
```

## Credits

- The note layout comes from the author's own project [ipynb-md-view](https://github.com/leekh4232/ipynb-md-view) (MIT, same copyright holder).
- The theme contains no third-party code, fonts, icons or images. Icons in the screenshots are drawn by Obsidian.
- The idea of a dark sidebar with a green accent was inspired by admin dashboard templates. The colors were chosen for this theme, and no code was taken from any template.

## License

[MIT](./LICENSE). Copyright (c) 2026 Lee Kwangho.

---

## 한국어

노트를 잡지 기사처럼 보여 주는 옵시디언 테마입니다. 큰 제목, 설명, 날짜와 태그가 차례로 나오고 왼쪽에는 짙은 남색 사이드바가 있습니다. 라이트와 다크를 모두 지원합니다.

개인이 만든 비공식 테마입니다. Obsidian과 제휴하거나 보증받지 않았습니다.

### 특징

- 파일 이름이 제목이 됩니다. 읽기 보기에서는 `description` 속성이 제목 아래에 큰 글로, 나머지 속성은 그 아래 한 줄로 보입니다
- 왼쪽 사이드바와 코드 블록은 라이트와 다크에서 같은 어두운 색을 씁니다
- 콜아웃은 경고와 오류가 빨강, 성공이 초록, 나머지가 파랑입니다
- 설정에서 고른 글꼴과 글자 크기를 따릅니다
- 네트워크에서 아무것도 불러오지 않습니다

### 설치

옵시디언 1.6.2 이상이 필요합니다.

1. 이 저장소의 최신 릴리스에서 `manifest.json`과 `theme.css`를 내려받습니다.
2. 보관함의 `.obsidian/themes/Masthead/` 폴더에 두 파일을 넣습니다.
3. **설정 → 모양 → 테마**에서 **Masthead**를 고릅니다.

### 제목과 속성

제목을 보려면 **설정 → 모양**에서 노트 안에 제목을 표시하는 설정을 켭니다. 읽기 보기에서는 `description`, `date`, `updated`, `tags`의 속성 이름을 숨기고, 편집할 때는 모든 이름을 보여 줍니다.

### 글꼴

글꼴 파일은 들어 있지 않습니다. 이름만 지정하므로 기기에 설치된 글꼴을 쓰고, 없으면 시스템 글꼴로 보입니다. 화면은 Pretendard, 본문은 Noto Sans KR, 코드는 D2Coding입니다.

### 읽기 화면 조절

함께 쓰는 플러그인 [Masthead Controls](https://github.com/leekh4232/obsidian-masthead-controls)를 설치하면 노트 위쪽에 본문 넓이, 글자 크기, 라이트/다크 단추가 생깁니다. 플러그인 없이도 테마는 그대로 동작합니다.

### 색 바꾸기

색은 `theme.css` 맨 앞의 `--mh-`로 시작하는 변수에 모여 있습니다. CSS 스니펫에서 같은 변수를 다시 정하면 바뀝니다.

### 출처

- 본문 모양은 같은 저작권자의 프로젝트인 [ipynb-md-view](https://github.com/leekh4232/ipynb-md-view)(MIT)에서 가져왔습니다.
- 제3자의 코드, 글꼴, 아이콘, 이미지는 들어 있지 않습니다. 스크린샷의 아이콘은 옵시디언이 그린 것입니다.
- 어두운 사이드바에 초록 강조색을 쓰는 구성은 관리자 화면 템플릿에서 영감을 받았습니다. 색은 이 테마에 맞게 새로 정했고, 템플릿의 코드는 가져오지 않았습니다.

### 라이선스

[MIT](./LICENSE). Copyright (c) 2026 Lee Kwangho.
