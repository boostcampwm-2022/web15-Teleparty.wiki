```tsx
import React from 'react'
import ReactDOM from 'react-dom/client'

import App from './App'

ReactDOM.createRoot(document.getElementById("root") as HTMLElement).render(
  // 이자쉭 머임?? 빼도 잘 동작하는데요..?
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
```

## 동기

- 컴포넌트 함수나 useEffect에 전달한 콜백이 2번씩 호출되어 곤란한 상황을 겪은 적이 있다.
- 검색해보니 StrictMode 때문이라는데, 제거하니 코드가 의도한대로 작동하여 만족스러웠다.
- 근데… 진짜 제거해도 되는걸까? StrictMode에 대해 알아보자.

## React.StrictMode

- StrictMode는 어플리케이션 내의 잠재적인 문제를 알아내기 위한 도구이다.
- 개발 모드에서만 적용되므로, 배포 모드에까지 영향을 미치진 않는다.
- React 공식 문서에서 제공하는 StrictMode가 찾아낼 수 있는 것은 다음과 같다.
    - [[안전하지 않은 생명주기를 사용하는 컴포넌트 발견](https://ko.reactjs.org/docs/strict-mode.html#identifying-unsafe-lifecycles)](https://ko.reactjs.org/docs/strict-mode.html#identifying-unsafe-lifecycles)
    - [[레거시 문자열 ref 사용에 대한 경고](https://ko.reactjs.org/docs/strict-mode.html#warning-about-legacy-string-ref-api-usage)](https://ko.reactjs.org/docs/strict-mode.html#warning-about-legacy-string-ref-api-usage)
    - [[권장되지 않는 findDOMNode 사용에 대한 경고](https://ko.reactjs.org/docs/strict-mode.html#warning-about-deprecated-finddomnode-usage)](https://ko.reactjs.org/docs/strict-mode.html#warning-about-deprecated-finddomnode-usage)
    - [[예상치 못한 부작용 검사](https://ko.reactjs.org/docs/strict-mode.html#detecting-unexpected-side-effects)](https://ko.reactjs.org/docs/strict-mode.html#detecting-unexpected-side-effects)
    - [[레거시 context API 검사](https://ko.reactjs.org/docs/strict-mode.html#detecting-legacy-context-api)](https://ko.reactjs.org/docs/strict-mode.html#detecting-legacy-context-api)
    - [[Ensuring reusable state](https://ko.reactjs.org/docs/strict-mode.html#ensuring-reusable-state)](https://ko.reactjs.org/docs/strict-mode.html#ensuring-reusable-state)
- 위험한 요소를 검사하거나 경고를 제공하는 것을 볼 수 있다.
- 하지만.. 왜 2번 호출되는지 모르겠어!!!

### 예상치 못한 부작용 검사

- **렌더링** 단계는 특정 환경(예를 들어, DOM과 같이)에 어떤 변화가 필요한 지 결정하는 단계이다. 이 과정에서 React는 `render`를 호출하여 이전 렌더와 결과값을 비교합니다.
- **커밋** 단계는 React가 변경 사항을 반영하는 단계이다(React DOM의 경우 React가 DOM 노드를 추가, 변경 및 제거하는 단계를 말합니다). 이 단계에서 React는 `componentDidMount` 나  `componentDidUpdate` 와 같은 생명주기 메서드를 호출합니다.
- 커밋 단계는 일반적으로 매우 빠르나, 렌더링 단계는 이에 비해 느리다.
- 이로인해 곧 추가될 `concurrent` 모드는 렌더링 작업을 더 작은 단위로 나누고, 작업을 중지했다 재개하는 식으로 브라우저가 멈추는 것을 피한다. 그렇기 때문에 React는 커밋하기 전에 렌더링 단계의 생명주기 메서드를 여러 번 호출하거나 아예 커밋을 하지 않을 수도(에러 혹은 우선순위에 따른 작업 중단) 있다.
- 렌더링 단계 생명주기 메서드는 클래스 컴포넌트의 메서드를 포함해 다음과 같다.
    - `constructor`
    - `componentWillMount` (or `UNSAFE_componentWillMount`)
    - `componentWillReceiveProps` (or `UNSAFE_componentWillReceiveProps`)
    - `componentWillUpdate` (or `UNSAFE_componentWillUpdate`)
    - `getDerivedStateFromProps`
    - `shouldComponentUpdate`
    - `render`
    - `setState` 업데이트 함수 (첫 번째 인자)
- `concurrent` 모드에서 위의 메서드들은 한번 렌더링될 때 여러 번 호출될 수 있기 때문에, 부작용을 포함하지 않는 것이 중요하다(함수가 순수하지 않다면, 변경된 외부 상태와 쪼개진 작업에 의해 결과가 처음 의도했던 것과 달라질 수 있음).
- Strict 모드가 자동으로 부작용을 찾아주는 것은 불가능하나, 하지만, 조금 더 예측할 수 있게끔 만들어서 문제가 되는 부분을 발견할 수 있게 도와준다. 이는 아래의 함수를 의도적으로 이중으로 호출하여 찾을 수 있다. 두번 호출했는데 결과가 다르다면? `concurrent` 모드에서 문제가 될  수 있다!
    - 클래스 컴포넌트의 `constructor`, `render` 그리고 `shouldComponentUpdate` 메서드
    - 클래스 컴포넌트의 `getDerivedStateFromProps` static 메서드
    - 함수 컴포넌트 바디
    - State updater 함수 (`setState`의 첫 번째 인자)
    - `useState`, `useMemo` 그리고 `useReducer`에 전달되는 함수

## 결론

- 결국 concurrent에서 의도치 않은 버그를 찾기 위해 컴포넌트 함수를 2번씩 호출하여 이를 찾는 것이었다.
- 레거시 코드도 없고, concurrent 모드를 적용하지 않을 우리 프로젝트는 StrictMode가 필요 없을 것 같다.
- concurrent 모드를 적용한다고 하면, 모든 생명주기 메서드를 pure하게 구현하고, StrictMode를 이용해 이를 검사하면 좋겠으나, 우리 프로젝트에 이정도의 렌더링 최적화를 적용해야 할지 의문.

[Strict 모드 - React](https://ko.reactjs.org/docs/strict-mode.html#ensuring-reusable-state)

[노션 문서](https://puzzled-dingo-f69.notion.site/React-StrictMode-6fb02890615b475ea5a0c604c1dcd8ce)