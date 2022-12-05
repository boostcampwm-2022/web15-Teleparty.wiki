## 문제 발생

- 그림 퀴즈에 제일 중요한 요소인 그림을 그릴 수 있는 컴포넌트를 구현하였다.
- 제일 기본이 되는 곡선을 마우스로 그릴 수 있는 컴포넌트를 빠르게 구현했다.
- 약 10초정도 마우스를 꾹 누르고 그림을 그렸을 때 프레임 드랍이 심하게 일어나기 시작했다.

## 성능 문제를 수치화하기

![Untitled](https://user-images.githubusercontent.com/62554964/205646766-a45e0aca-519c-48fc-b9bf-4312b3347f51.png)

- chrome devtools의 FPS 미터기를 이용해 측정해봤다.
- 2.4 fps??? 1초에 화면이 2~3회밖에 렌더링이 되지 못하는 것을 수치적으로 파악할 수 있었다.

![Untitled](https://user-images.githubusercontent.com/62554964/205646835-2ed8b9d5-feb3-4a8f-a2ca-48d58d67eafa.png)

- System(캔버스 렌더링)이 수행시간의 70%를 차지하고 있는 것을 발견했다.
- 오래 측정할 수록 System이 차지하는 비율이 극적으로 늘어난다.
- 캔버스의 렌더링 횟수를 줄여야한다..!

## 원인 파악하기

- 수치화해보니 Canvas 내용물 렌더링에 대부분의 시간을 소요하고있는 것을 확인했다.
- 동시 편집 상황을 고려하여, 캔버스에 그림을 그릴 때 점들을 모아 데이터 형태(Shape 클래스를 상속하는 클래스들)로 보관하고, 이를 캔버스 렌더링시에 다시 그리는 식으로 구현했다. = 그림을 오래 그릴수록, 쌓인 데이터가 많아지고, 이를 다시 렌더링하기에 캔버스가 O(n)의 시간복잡도를 갖게 된 것.
- 그림 데이터를 점 형태의 데이터로 직렬화하여 다른 플레이어에게 보내야하는 상황이었기에, 캔버스에 그림을 그릴 때 아무것도 저장하지 않고 해당 데이터를 쓰지 않는 식으로 구현하는 것은 불가능했다. 다른 유저에게 받은 데이터도 받아 렌더링을 해야하기 때문에, 모든 도형을 다시 그려야만 했다.

```tsx
const drawAllShapes = () => {
  const ctx = canvasRef.current?.getContext("2d");
  for (const shape of shapeList.current) {
    ctx && shape.draw(ctx);
  }
};
```

- `drawAllShapes` 는 `mousemove` 이벤트가 발생할 때마다 실행되고 있었는데, 모든 shape를 다시 draw하기 때문에 해당 함수가 성능을 극적으로 낮추고 있었다.
- 해당 함수와 관련된 곳들을 개선해야한다!

## 아이디어

- `drawAllShapes` 의 **초당 실행 횟수**를 줄이자.
- shape 자체의 갯수를 줄이는건 불가능하지만, 곡선(Line 클래스) 하나가 갖는 **점의 갯수를 줄이자**.
- 모든 도형을 그리지 말고, 그림 그리기를 시작할 때 **캔버스를 캡쳐**한 후, 해당 이미지만 한번 그리자.

## 1. drawAllShapes의 초당 실행 횟수를 줄이자.

- 제일 먼저 떠오르는 것은 `debounce`, `throttle` 기법이다.
- 일정한 시간 간격 내에 함수가 한번만 실행되게 함으로써 함수 호출 횟수를 크게 줄일 수 있을 것으로 보이나, 유저 경험을 해칠 가능성이 있었다.
- 100ms에 한번 렌더링이 실행되게 되면, 사용자가 보기엔 거의 100ms만큼 늦게 그림이 그려지는 것으로 보일 것이고, 실제로 해본 결과 선을 그리는 것이 아니라, 선이 따라오는 것처럼 보여 좋지 않은 방법이었다.
- 60fps에 맞춰 `drawAllShapes`가 실행되게 할 수 없을까? → 유의미한 최적화인지 확인하기 위해 **한 프레임에 몇개의 렌더링 요청이 낭비**되고 있는지 확인해볼 필요가 있었다.

![Untitled](https://user-images.githubusercontent.com/62554964/205646988-3948a696-76a5-4e54-aff1-da14c599c380.png)


- 확인 결과, 20ms 사이에 5~6번의 **mousemove** 이벤트가 일어나고 있었다!
- 즉, 거의 4ms에 한번씩 `drawAllShapes`가 호출되고 있는 상황이고, 60fps(16.67ms) 환경에서 **한프레임에 거의** **3~4번의 렌더링 명령은 자원만 소모한 채 사용자 화면에 온전히 보여지지 못하고** 사라진다.
- 해당 현상을 **Partially Presented Frame**으로 확인할 수 있었다. (심지어 240fps 환경에서도 해당 현상이 발생하는 것을 볼 수 있다.)

![Untitled](https://user-images.githubusercontent.com/62554964/205647013-5c02196e-e388-4850-90d9-34079ed7c191.png)

- **한 프레임 단위의 debounce**를 적용하면 사용자 경험을 해치지 않는 선에서 최대한의 최적화가 가능할 것으로 보인다!

```tsx
/**
 * 프레임 단위 디바운스가 적용된 함수를 반환합니다.
 * @param fn
 */
export const debounceByFrame = <Params extends any[]>(
  func: (...args: Params) => any
) => {
  let requestAnimationFrameId = 0;
  return (...args: Params) => {
    cancelAnimationFrame(requestAnimationFrameId);
    requestAnimationFrameId = requestAnimationFrame(() => {
      func(...args);
    });
  };
};
```

- `drawAllShapes`를 위의 `debounceByFrame`으로 감싸고 실행한 후의 결과를 확인해보자.

![Untitled](https://user-images.githubusercontent.com/62554964/205647102-b35db9a8-f39e-4d5e-ba81-d2e5cca77eff.png)

- 낭비되는 프레임을 극적으로 줄일 수 있었다!
- 해당 최적화로 거의 3배정도(약 30~40초)의 시간을 프레임 드랍 없이 버틸 수 있게되었다.

[해당 PR](https://github.com/boostcampwm-2022/web15-Teleparty/pull/18)

## 2. 하나의 곡선을 표현하는 점의 갯수를 줄여보자.

```tsx
export default class Line extends Shape {
  protected points: Point[] = [];

draw(ctx: CanvasRenderingContext2D) {
    for (const { x, y } of this.points) {
      // 점들을 순회하며 곡선을 만들어낸다.
    }
  }
  // more code...
}
```

- 하나의 Line 클래스는 여러개의 점으로 이루어져 있고, 해당 점들을 이음으로써 곡선을 표현한다.
- 약 **1초**동안 드래그하여 선을 그렸을 때, 무려 **723개의 점**이 발생하는 것으로 확인됨!!!
- 해당 점의 갯수를 줄인다면, 렌더링 속도 개선 및 데이터 전송량을 줄이는데 큰 도움이 될 것이라 생각하여 점을 줄여보기로 했다.

![Untitled](https://user-images.githubusercontent.com/62554964/205647224-6b8a13dc-5f13-42e8-85d9-e7e1158fa443.png)

- 해당 상황에서, 직선을 그리기 위해 2번 점의 정보는 필요가 없다(1번과 3번만 잇기).
- 그렇다면, **1번점과 2번점의 각도와, 2번점과 3번점의 각도가 동일**하다면**,** 2번 점을 제거할 수 있을 것이다!!!
- 아래 코드로 해당 아이디어를 구현했다.

```tsx
pushPoint(point: Point) {
    const prevPoint = this.points.at(-1);
    const prevPrevPoint = this.points.at(-2);

    // 이전 점이 없을 시 그냥 push
    if (!prevPoint || !prevPrevPoint) {
      this.points.push(point);
      return;
    }

    const dy = point.y - prevPoint.y;
    const dx = point.x - prevPoint.x;
    // 같은 위치에 점이 찍힌경우 무시
    if (dy === 0 && dx === 0) return;

    const prevDy = prevPoint.y - prevPrevPoint.y;
    const prevDx = prevPoint.x - prevPrevPoint.x;

    const theta = Math.atan2(dy, dx);
    const prevTheta = Math.atan2(prevDy, prevDx);

    // 이전 점들과 유사한 각도인 경우, 점을 추가하지 않고 바로 이전 점을 업데이트
    if (Math.abs(prevTheta - theta) < 0.001) {
      prevPoint.x = point.x;
      prevPoint.y = point.y;
      return;
    }

    // 이전 점들과 공통된 성분이 없을 경우, 그냥 push
    this.points.push(point);
}
```

![Untitled](https://user-images.githubusercontent.com/62554964/205647349-641b0275-7aac-4b74-903c-a750e0ab3d88.png)

- 거의 절반을 제거할 수 있었다. 굿!

[해당 PR](https://github.com/boostcampwm-2022/web15-Teleparty/pull/18)

## 3. drawAllShapes 대신, 그리기를 시작할 때 **캔버스를 캡쳐해 사용하기**

- 굳이 저장되어있는 모든 도형을 다시 그릴 필요가 있을까?
- 캔버스에 이미 그려져있는 그림을 이미지화 한 후, 그것을 사용한다면 **수많은 도형 그리기 연산 과정을 이미지 그리기 하나로 대체**할 수 있다.
- 긴 말이 필요없다. 아래 코드를 보자.

```tsx
const canvasImageData = useRef<ImageData | null>(null);

// 1. 그리기 시작시 아래 코드를 실행해 imageData를 저장해둔다.
const captureCanvas = () => {
  const canvas = canvasRef.current;
  const ctx = canvas?.getContext("2d");
  if (!canvas || !ctx) return;

  const imageData = ctx.getImageData(0, 0, canvas.width, canvas.height);
  canvasImageData.current = imageData;
};

// 2. imageData가 있다면 Shape 객체들을 그리지 않고, 이미지만 그린다.
const drawAllShapes = debounceByFrame(() => {
    const canvas = canvasRef.current;
    const ctx = canvas?.getContext("2d");
    if (!canvas || !ctx) return;

    // draw saved image to canvas
    if (canvasImageData.current) {
      ctx.putImageData(canvasImageData.current, 0, 0);
    } else {
      // draw all shapes
      for (const shape of shapeList.current) {
        shape.draw(ctx);
      }
    }

    // more codes...
  });
```

[해당 PR](https://github.com/boostcampwm-2022/web15-Teleparty/pull/64)

## 결과

- 측정 방법: 1분동안 계속해서 `mousemove` 이벤트를 발생시키며 그림을 그려봤다.

![Untitled](https://user-images.githubusercontent.com/62554964/205647362-5d18a19d-1025-4295-8ec1-72821f32eef6.png)

1. **Partially Presented Frame, dropped frame이 완전히 사라졌다.**
2. 실행 시간의 70%를 차지하던 System이 3%의 수준으로 내려왔다.
3. 실행 시간의 7%를 차지하던 Idle이 75%의 수준으로 올라왔다.

[노션 링크](https://puzzled-dingo-f69.notion.site/Canvas-027620256a3942669ca27677d60fc326)



































































































































































































