## Web Audio API 초 간단 정리

- HTML5에선 `<audio>` element를 이용해 오디오를 재생할 수 있다.

```js
<audio controls src="audio.mp3" ></audio>
```

- 단순 재생이 아니라, 소리를 데이터를 분석해 시각화하고, 여러 효과를 추가하거나, 잡음을 제거하는 등의 추가적인 제어를 위해서 **Web Audio API**를 이용할 수 있다.
- Web Audio API를 이용하는 방법은 다음과 같다.
    1. audio context를 생성한다.
    2. context 내에서, 음원을 생성한다. `<audio>`, osciliator, stream 등등..
    3. effect node를 추가한다. `[BiquadFilterNode](https://developer.mozilla.org/en-US/docs/Web/API/BiquadFilterNode)`, `[GainNode](https://developer.mozilla.org/en-US/docs/Web/API/GainNode)` 등등..
    4. 오디오의 목적지를 선택한다. 대표적인 예시로 우리의 시스템 스피커 가 될 수 있다.
    5. 음원, effect node들, 목적지를 연결한다.
    
![image](https://user-images.githubusercontent.com/62554964/206909054-3b94ae36-649d-4798-84f3-cf432807f4e6.png)
    
- 더 자세한 개념과 다양한 Node들은 공식 문서가 충분히 잘 설명해주고 있으므로, 굳이 여기에 정리하지 않고, 우리의 목표인 **음성 감지**를 어떻게 할 수 있을지를 알아보자!

## AnalyserNode

- `AnalyserNode`는 **real-time frequency**와 **time-domain analysis** 정보를 제공하기 위한 node이다.
- 전달받은 audio stream을 가공하지 않고 그대로 내보내는 node이다.
- 오디오에 특별한 효과를 준 결과물을 생성하지 않고, 데이터를 생성하고, 가공하여, 시각화를 할 수 있게 해준다.
- 복잡한 용어가 등장했지만, 아마 시간에 따른 음원의 크기, 주파수 정보를 제공하는 것으로 보인다.
- `AnalyserNode.getByteFrequencyData()`를 이용해, 주파수 대역별 크기를 얻어올 수 있다.

![image](https://user-images.githubusercontent.com/62554964/206909058-455b3e3b-1652-4364-99fd-5f57c30325c1.png)

- 왼쪽이 시간에 따른 주파수 데이터, 오른쪽이 주파수 대역별 크기를 나타내는 정보이다. AnalyserNode가 내부적으로 `fast fourier transform`이라는 알고리즘을 이용해 왼쪽의 데이터에서 오른쪽의 데이터로 변환해 우리에게 제공해주는 것이다. 이것을 시간 도메인에서 주파수 도메인으로 변경되었다라고 한다.
- 중요한 것은 저렇게 얻어낸 주파수 대역별 크기가 곧 음성의 크기라고 해석할 수 있기 때문에, 해당 정보를 이용해 음성이 입력되고 있는지 아닌지를 쉽게 알 수 있다는 것이다.

## AnalyserNode.getByteFrequencyData()

- 현재 주파수 정보를 전달받은 Uint8Array에 복사하는 함수이다.
- 주파수 대역별 크기를 0~255사이의 값(해당 주파수의 크기)으로 전달해준다.
- 배열의 각 아이템은 특정한 주파수 대역을 나타내며, 샘플 레이트의 절반 까지를 나타낸다고 한다.
- 그렇다면, `AnalyserNode.getByteFrequencyData()`로 얻어낸 주파수 대역별 크기들을 평균내어, 일정한 값 이상이면, 음성이 인식되었다고 봐도 될 것이다.

## 코드

```jsx
const main = async () => {
  // AudioContext와, 그를 구성할 source(stream), analyser를 생성하고, 연결한다. 
  const audioCtx = new (window.AudioContext || window.webkitAudioContext)();
  const stream = await navigator.mediaDevices.getUserMedia({
    audio: true,
    video: false,
  });
  const source = audioCtx.createMediaStreamSource(stream);
  const analyser = audioCtx.createAnalyser();
  analyser.fftSize = 2048;
  source.connect(analyser);

  // 주파수 대역별 크기를 담을 배열 생성
  const bufferLength = analyser.frequencyBinCount;
  const frequencyDataArray = new Uint8Array(bufferLength);

  // 시각화할 캔버스 가져오기
  const CANVAS_WIDTH = 500;
  const CANVAS_HEIGHT = 500;
  const canvas = document.getElementById("oscilloscope");
  const canvasCtx = canvas.getContext("2d");

  // 시각화할 원 가져오기
  const greenCircle = document.querySelector(".circle");

  // raf 재귀를 돌며, 각 주파수 대역의 크기를 캔버스에 시각화한다.
  function draw() {
    requestAnimationFrame(draw);

    // 각 주파수별 대역의 크기를 가져온다.
    analyser.getByteFrequencyData(frequencyDataArray);

    // 각 주파수 대역의 크기를 캔버스에 시각화한다.
    canvasCtx.fillStyle = "rgb(0, 0, 0)";
    canvasCtx.fillRect(0, 0, CANVAS_WIDTH, CANVAS_HEIGHT);
    const barWidth = (CANVAS_WIDTH / bufferLength) * 2.5;
    let barHeight;
    let x = 0;
    for (let i = 0; i < bufferLength; i++) {
      barHeight = frequencyDataArray[i];

      canvasCtx.fillStyle = `rgb(${barHeight + 100}, 50, 50)`;
      canvasCtx.fillRect(x, CANVAS_HEIGHT - barHeight / 2, barWidth, barHeight / 2);

      x += barWidth + 1;
    }

    // 일정 크기 이상의 신호가 감지된 경우, 초록색 원으로 표시한다
    // volume: 0 ~ 255
    const volume = frequencyDataArray.reduce((prev, cur) => prev + cur, 0) / frequencyDataArray.length;
    if (volume > 5) {
      greenCircle.classList.add("active");
    }
    else {
      greenCircle.classList.remove("active");
    }
  }

  draw();
};

main();
```

## 결과물

![음성 시각화](https://user-images.githubusercontent.com/62554964/206909066-f0609f63-8b58-4d5f-89bc-e9fe098fbb21.gif)

## 후기

- husky를 적용할 때도 그렇고, 공식문서가 정말 큰 도움이 된다. API를 이용하는 예제까지 이렇게 상세하게 나와있을 것이라 생각을 못했는데, 큰 도움을 받았다.
- fft와 샘플 레이트등의 단어를 오랜만에 들어 정말 기억이 안나서 힘들었다. 하지만 해당 단어들의 뜻을 정확히 모르더라도, 사실 구현하는데 큰 문제는 없었다. 이게 추상화의 힘! 하지만 기회가 된다면 해당 단어들에 대해 더 깊게 학습해보고 싶긴 하다.
- `AnalyserNode`를 이용하면, 내가 그토록 하고싶었던 일정 데시벨 이하의 소리를 제거하는 기능을 구현해 볼 수 있을 것 같다.아마 `GainNode`를 이용하여, AnalyserNode로 얻은 소리의 크기가 기준보다 작을 때, `GainNode`의 `value`를 0으로 설정하면 될 것 같다!!

[노션 정리](https://puzzled-dingo-f69.notion.site/Web-Audio-API-af9f6bd0b8014533b31de596262dae21)