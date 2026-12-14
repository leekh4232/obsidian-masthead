# 옵시디언 테마 Masthead 배포 지침

옵시디언 테마 `Masthead`와 플러그인 `Masthead Controls`를 공식 목록에 올리는 작업을 이어서 하기 위한 지침임. 2026-12-14 기준으로 두 저장소의 공개와 `1.0.0` 릴리스는 끝났고, **공식 목록 제출만 남음**

## 저장소

```bash
cd ~/workspace
git clone git@github.com:leekh4232/obsidian-masthead.git
git clone git@github.com:leekh4232/obsidian-masthead-controls.git
```

- 이미 클론한 폴더는 `git pull`로 최신 상태로 맞춤
- 제출만 할 때는 파일을 고치거나 새로 릴리스할 필요가 없음

## 공식 목록 제출

### 제출 전 확인

- **테마 이름 `Masthead`와 플러그인 id `masthead-controls`는 제출한 뒤 바꿀 수 없음**
- 제출할 때 개발자 정책과 계속 관리하겠다는 확인에 동의하게 됨. 로그인과 동의는 저장소 주인이 직접 함

### 계정 연결

1. https://community.obsidian.md 에서 **Sign in**으로 로그인함
2. **Profile** → **GitHub** → **Connect**로 `leekh4232` 계정을 연결함
3. 같은 화면의 **Action required notifications**를 켬. 고칠 것이 생기면 이메일로 알려 줌

### 테마

**Themes** → **New theme**에서 아래 값을 넣고 **Submit**을 누름

- GitHub repository URL: `https://github.com/leekh4232/obsidian-masthead`
- Owner: 본인
- Screenshot path: `screenshot.png`
- Supported modes: **Dark**, **Light** 모두 선택

### 플러그인

**Plugins** → **New plugin**에서 아래 값을 넣고 **Submit**을 누름

- GitHub repository URL: `https://github.com/leekh4232/obsidian-masthead-controls`
- Owner: 본인
- 이름과 설명은 `manifest.json`에서 자동으로 읽음

가격을 묻는 칸이 나오면 둘 다 **Free**를 고름

## 심사 지적 대응

- 자동 검사 결과는 제출한 항목의 화면에 나옴. **Error**가 남아 있으면 앱 안에서 설치할 수 없음
- 라이트/다크 단추는 공개 API가 없어 앱 명령 `theme:toggle-light-dark`를 실행함. 이 부분이 지적될 수 있음
- 플러그인은 빌드 없이 `require`를 사용함. 이 부분도 지적될 수 있음
- 고친 뒤에는 새 버전을 릴리스함. 다시 제출할 필요는 없음

## 새 버전 릴리스

1. 해당 저장소에서 고치고 `manifest.json`의 `version`을 올린 뒤 push함
2. 버전과 같은 이름의 태그를 push함. 예: `1.0.1`(앞에 `v`를 붙이지 않음)
3. Actions가 만든 초안 릴리스에 아래 파일이 있는지 확인하고 공개함
   - 테마: `manifest.json`, `theme.css`
   - 플러그인: `main.js`, `manifest.json`, `styles.css`
4. 새 버전이 목록에 보이지 않으면 항목 화면의 **...** → **Check for new releases**를 누름

## 수정 규칙

- 테마는 CSS만 사용함. 단추처럼 스크립트가 필요한 기능은 플러그인에 넣음
- 다른 제품의 CSS나 색을 복사하지 않음. `LICENSE`와 README의 Credits를 지우지 않음
- 공개 저장소이므로 개인 정보와 개인 노트를 넣지 않음
- 디자인 변경은 릴리스 전에 스크린샷을 보여 주고 승인을 받음

## 확인하지 못한 항목

- 실제 휴대폰과 태블릿, Windows, Linux
- 최소 버전(테마 `1.6.2`, 플러그인 `1.8.7`)의 실제 화면
- 실제 보관함에서 플러그인 단추를 누른 결과(임시 보관함에서는 정상)

## 공식 문서

- 테마 제출: https://docs.obsidian.md/themes/app-themes/submit-theme
- 플러그인 제출: https://docs.obsidian.md/plugins/releasing/submit-plugin
