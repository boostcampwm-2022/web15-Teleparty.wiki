## 기능

- 모듈 번들러
- 개발 서버 사용중 [[Hot Module Replacement(HMR)](https://vitejs-kr.github.io/guide/features.html#hot-module-replacement)](https://vitejs-kr.github.io/guide/features.html#hot-module-replacement)를 제공해 코드를 업데이트했을 때 페이지 전체를 다시 로드하지 않고, 어플리케이션 상태를 유지한 채로 업데이트를 반영

## 동기

- 웹 어플리케이션이 발전함에 따라 JavaScript 모듈의 갯수가 극적으로 증가
- 이러한 상황에서 기존의 JavaScript 기반의 모듈 번들러(Webpack)은 성능이 좋지 않아 개발 서버를 가동할 때 오랜 시간을 기다려야 하고, HMR을 사용하더라도 변경된 내용이 적용될 때까지 수 초 이상 소요
- Vite가 이를 해결!

### 어떻게 해결하는가?

- 콜드-스타트 방식으로 개발 서버를 구동할 때, 번들러 기반의 도구(Webpack)의 경우 애플리케이션 내 모든 소스 코드에 대해 크롤링 및 빌드 작업을 마쳐야 실제 페이지를 제공할 수 있음.
- vite는 이 문제를 **dependencies** 그리고 **source code** 두 가지 카테고리로 나누어 개발 서버를 시작하도록 함으로써 해결.
    - **Dependencies**: 개발 시 그 내용이 바뀌지 않을 일반적인(Plain) JavaScript 소스 코드. 기존 번들러로는 컴포넌트 라이브러리와 같이 몇 백 개의 JavaScript 모듈을 갖고 있는 매우 큰 디펜던시에 대한 번들링 과정이 매우 비효율적이었고 많은 시간을 필요로 함 → Vite는 Esbuild를 이용한 사전 번들링 기능을 제공 → JavaScript가 아닌 Go를 이용하기 때문에 매우 빠름
    - **Source code:** JSX, CSS 또는 Vue/Svelte 컴포넌트와 같이 컴파일링이 필요하고, 수정 또한 매우 잦은 Non-plain JavaScript 소스 코드. Vite dev server는 Native ESM을 이용해 소스 코드를 제공하기때문에 처음부터 전부 로딩하지 않아도 됨.
    
![bundler](https://user-images.githubusercontent.com/62554964/202896589-cea3ef09-2824-49c6-8142-47d13d72979c.png)

    

- HMR을 어떻게 빠르게 제공하는가?
    - vite는 ESM을 이용하기 때문에, 어떤 모듈이 수정되었을 때 해당 모듈만을 교체함.
    - 브라우저에서 해당 모듈을 이용하면 해당 모듈을 전달하면 끝.
    - 즉, 앱 사이즈가 커져도, HMR을 포함한 갱신 시간은 늘어나지 않음. O(1)

### 빌드(번들링)는??

- Esbuild는 매우 빠르나, 번들링에 필수적인 Code-splitting등의 기능이 부족하고, 안정적이지 않음(버전 낮음).
- 그래서 번들링시에는 Rollup을 사용한다.

[공식 문서](https://vitejs-kr.github.io/guide/)

## 벤치마크

cpu: i5-4690

### webpack(CRA)

- 프로젝트 생성: 2분
- 개발 서버 실행: 14초
- 빌드: 12초

### Vite

- 프로젝트 생성: 3초????? + 10초(npm install)
- 개발 서버 실행: 1초
    
![build-time](https://user-images.githubusercontent.com/62554964/202896593-847120dc-dbe3-4152-93a7-c83b2af49527.png)

- 빌드: 4초

## 결론

- 개발 서버 실행, HMR, 빌드 모두 Webpack보다 월등한 속도를 자랑한다!
- 일단 여기까지 봤을 땐, Vite가 훨신 좋은 개발자 경험을 제공할 것으로 보여 프로젝트에 도입.
- 걸리는 점은, Webpack에 비해 **작은 커뮤니티**와, **빌드 결과물 퀄리티**가 Webpack에 비해 안좋지 않을까 하는 막연한 두려움이다.
- 기회가 된다면 Vite 내부적으로 사용하는 번들러인 **esbuild**와 **rollup**을 학습해보는 것도 좋을 것이다.

[노션](https://puzzled-dingo-f69.notion.site/Vite-411498e7f56946718321a724a295bfcb)
