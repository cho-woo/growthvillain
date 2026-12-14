# 포트폴리오 V2 작업 안내

이 브랜치는 조우형 포트폴리오 V2의 소스입니다. 저장소는 `cho-woo/growthvillain`, 배포 브랜치는 `codex/portfolio-v2-experience`입니다. V2의 Cloudflare Pages 프로젝트는 `jowoohyung-portfolio`이고, 이 브랜치의 변경 사항은 [포트폴리오 V2](https://codex-portfolio-v2-experienc.jowoohyung-portfolio.pages.dev/)에 자동으로 배포됩니다. 이 작업의 대상 브랜치는 V2 브랜치로 한정합니다.

## 수정 및 배포

1. 수정 전에 GitHub에서 V2 브랜치의 최신 커밋과 대상 파일을 확인합니다. Cloud 작업 환경에서는 해당 브랜치에서 작업합니다. 체크아웃 없이 GitHub 도구를 쓰는 경우에도 읽기와 쓰기 요청에 V2 브랜치를 명시하고, 파일 수정 시 최신 파일 SHA를 사용합니다.
2. 첫 화면은 `index.html`, 에런비 상세는 `projects/aerunb/index.html`, 전체 사례 목록은 `archive.html`에 있습니다. 스타일은 `css/v2.css`와 `css/unify.css`에서 수정합니다. 현재 HTML에는 초기 생성 이후 직접 반영한 수정이 있으므로 `build_v2.py`는 템플릿을 수정하는 작업에서만 그 영향을 확인한 뒤 사용합니다.
3. 코드 실행이 가능한 경우 `python build_cloudflare.py`로 배포 파일을 빌드하고 수정 범위를 확인합니다. 사용자가 배포까지 요청하면 V2 브랜치에 반영합니다. 여러 파일이 서로 의존하면 한 커밋으로 반영합니다.
4. 해당 커밋의 GitHub 검사에서 `Cloudflare Pages`가 성공할 때까지 확인하고, V2 주소에서 실제 수정된 화면이나 파일을 확인한 뒤 결과를 알려줍니다.

Cloudflare 자동 배포는 현재 GitHub 연결을 사용합니다. 작업 환경에 Cloudflare 토큰을 추가할 필요는 없습니다. 파일 위치와 로컬 실행 방법은 [README](README.md)에 있습니다.
