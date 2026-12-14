# 조우형 포트폴리오 V2

[포트폴리오 V2](https://codex-portfolio-v2-experienc.jowoohyung-portfolio.pages.dev/)는 GitHub의 `codex/portfolio-v2-experience` 브랜치와 연결되어 있습니다. 이 브랜치에 커밋하면 Cloudflare Pages의 `jowoohyung-portfolio` 프로젝트가 V2 주소에 자동 배포합니다. 기존 대표 주소는 별도의 `master` 브랜치에서 관리합니다.

## 다른 PC에서 브라우저로 수정

1. GitHub에 `cho-woo` 계정으로 로그인하고 [포트폴리오 V2 브랜치](https://github.com/cho-woo/growthvillain/tree/codex/portfolio-v2-experience)를 엽니다.
2. 파일 하나는 파일을 열어 연필 아이콘으로 수정합니다. 파일 여러 개를 함께 수정할 때는 [브라우저 편집기](https://github.dev/cho-woo/growthvillain/tree/codex/portfolio-v2-experience)를 엽니다.
3. `codex/portfolio-v2-experience` 브랜치에 커밋합니다. [브랜치 커밋 목록](https://github.com/cho-woo/growthvillain/commits/codex/portfolio-v2-experience/)에서 해당 커밋의 `Cloudflare Pages` 검사가 통과하면 V2 주소에서 변경 내용을 확인합니다.

## 다른 PC에서 Codex 또는 로컬 편집기로 수정

Git과 Python 3을 설치합니다. GitHub에 쓸 수 있는 계정으로 로그인한 뒤 V2 브랜치만 복제합니다. 복제된 `portfolio-v2` 폴더를 Codex나 편집기에서 엽니다.

```sh
git clone --depth 1 --single-branch --branch codex/portfolio-v2-experience https://github.com/cho-woo/growthvillain.git portfolio-v2
cd portfolio-v2
python build_cloudflare.py
python -m http.server 4174 --bind 127.0.0.1 --directory dist
```

macOS에서 Python 명령은 `python3`, Windows에서는 `py`를 사용할 수 있습니다. 로컬 화면은 [http://127.0.0.1:4174/](http://127.0.0.1:4174/)에서 확인합니다. 이후 작업을 시작할 때는 `git pull --ff-only`로 최신 내용을 받고, 수정한 파일을 커밋해 같은 브랜치에 푸시하면 자동 배포됩니다.

## 수정할 파일

- 첫 화면 문구와 구성은 `index.html`에서 수정합니다.
- 에런비 상세 화면은 `projects/aerunb/index.html`, 전체 사례 목록은 `archive.html`에 있습니다.
- 공통 스타일은 `css/v2.css`와 `css/unify.css`에 있습니다. 탐색과 모션, 사운드는 `js/v2.js`, `js/decision-field.js`, `js/sound.js`에 있습니다.
- 초기 V2를 생성하는 `build_v2.py`는 HTML을 다시 작성합니다. 현재 첫 화면과 상세 페이지에는 이후 직접 커밋한 수정이 있으므로, 문구나 디자인을 고칠 때는 위의 HTML과 CSS를 편집한 뒤 `python build_cloudflare.py`로 확인합니다.

Cloudflare의 빌드 명령은 `python build_cloudflare.py`, 출력 폴더는 `dist/`입니다. 배포본은 `noindex` 설정을 사용합니다. 미디어 파일은 빌드에서 Cloudflare의 파일별 25MiB 제한을 확인합니다.

초기 제작 과정과 참고 자료는 [소유자 안내서](docs/handbook.html)에 있습니다. 사례 원고와 초기 자료는 `content/projects.json`, `source/`, `research/`에서 찾을 수 있습니다. 배경음악은 Flint의 **Code Runner**이며, 제공된 MP3와 파일 정보는 `audio/`에 있습니다.
