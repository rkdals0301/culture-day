# 문화의 날

문화행사 정보를 둘러보는 Vue 웹 앱입니다. 행사 화면에서 사용하는 UI와 데이터 요청은 `src/`에 있고, 브라우저 테스트용 샘플은 `public/mock/`에 있습니다.

## 실행과 검사

Node.js 22로 프로젝트를 설치합니다.

```sh
npm ci
npm run serve
```

```sh
npm run lint
npm run build
npx playwright install chromium
npm test
```

환경별 실행과 빌드는 `serve-dev`, `serve-prod`, `build-dev`, `build-prod`를 사용합니다. [Vite 설정](vite.config.mjs)과 [행사 화면 테스트](tests/events.spec.mjs)를 참고하세요.
