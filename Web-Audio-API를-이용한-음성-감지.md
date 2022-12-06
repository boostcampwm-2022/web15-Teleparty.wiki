## Web Audio API 초 간단 정리

- HTML5에선 `<audio>` element를 이용해 오디오를 재생할 수 있다.

```html
<audio controls src="audio.mp3" ></audio>
```

- 단순 재생이 아니라, 소리를 데이터를 분석해 시각화하고, 여러 효과를 추가하거나, 잡음을 제거하는 등의 추가적인 제어를 위해서 **Web Audio API**를 이용할 수 있다.
- Web Audio API를 이용하는 방법은 다음과 같다.
    1. audio context를 생성한다.
    2. context 내에서, 음원을 생성한다. `<audio>`, osciliator, stream 등등..
    3. effect node를 추가한다. `[BiquadFilterNode](https://developer.mozilla.org/en-US/docs/Web/API/BiquadFilterNode)`, `[GainNode](https://developer.mozilla.org/en-US/docs/Web/API/GainNode)` 등등..
    4. 오디오의 목적지를 선택한다. 대표적인 예시로 우리의 시스템 스피커 가 될 수 있다.
    5. 음원, effect node들, 목적지를 연결한다.
    
![image](https://user-images.githubusercontent.com/62554964/205936671-7144326f-1abb-4410-916a-69e8a1dff8b0.png)

    
- 더 자세한 개념과 다양한 Node들은 공식 문서가 충분히 잘 설명해주고 있으므로, 굳이 여기에 정리하지 않고, 우리의 목표인 음성 감지를 어떻게 할 수 있는지를 알아보자!

## AnalyserNode

- `AnalyserNode`는 **real-time frequency**와 **time-domain analysis** 정보를 제공하기 위한 node이다.
- 전달받은 audio stream을 가공하지 않고 그대로 내보내는 node이다.
- 오디오에 특별한 효과를 준 결과물을 생성하지 않고, 데이터를 생성하고, 가공하여, 시각화를 할 수 있게 해준다.
- 복잡한 용어가 등장했지만, 아마 시간에 따른 음원의 크기, 주파수 정보를 제공하는 것으로 보인다.