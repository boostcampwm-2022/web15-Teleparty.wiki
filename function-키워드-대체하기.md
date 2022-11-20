## 동기

- 코드 컨벤션을 정할 때, function 키워드와 arrow function을 서로 다른 규칙으로 사용하고 있음을 발견(예시: 콜백은 arrow, 일반 함수는 function).
- 함수 선언할 때 어떤 문법을 사용할지 통일하면 좋겠다 → 일반 함수까지 다 arrow function으로 써도 되는걸까?

### function

- 일반 함수로 사용
- 생성자 함수로 사용
- 객체 메서드로 사용
- = 범용적에서 쓸 수 있어 좋으나, 오히려 그래서 문제가 될 수 있다.
    - this가 실행컨텍스트 생성 시점에 this를 바인딩함. 라이브러리 때문에 써야하는 경우가 아니라면 좋지 않아.. = 혼란을 가중시킨다

## ES6에서 function을 대체할 수 있는 기능들의 등장

### class

- 기존의 생성자 함수 + prototype을 class로 대체 가능
- class 안에서 선언한 메서드는 enumerable이 false로 잡힘 = 메서드가 for in문에서 잡히지 않는다.
- class로 만들면, hasOwnProperty같은 것으로 확인하지 않아도 된다. = 개발자가 신경쓸 부분이 줄어든다.
- 생성자함수는 그냥 호출이 가능 vs class는 그냥 호출이 불가능

### arrow function

- prototype이 없음 = 생성자 함수로 쓸 여지가 없으므로 더 가벼움
- 일반 함수에서 this를 쓸 경우가 있을까? 거의 없다고 본다. 만약 있다면 class로 써도 되지 않나?

### 메서드 축약형

- arrow function과 다른점: this 바인딩이 된다!

```tsx
class Shape {
  draw() {
    //...
  }
}
```

## function을 써야하는 경우

- generator 함수는 반드시 function* 키워드를 써야함.
- 사용하는 라이브러리에서 실행 컨텍스트 실행 시점의 this 바인딩을 위해 function 키워드로 콜백 함수를 받을 때
    - ex) [mongoose의 Instance methods](https://mongoosejs.com/docs/guide.html#methods)

### 결론

- 기존의 **function** 키워드는 다양한 목적에 두루 쓸 수 있는 만능 키워드임 ⇒ 무겁고, 상황에 따라 개발자가 추가적인 작업을 하거나, 안전장치를 마련해야할 수 있고, 함수의 목적성이 바로 파악되지 않을 수 있음.
- ES6에 추가된 새로운 문법들로 function 키워드를 제거해봐도 좋겠다!


[노션 링크](https://puzzled-dingo-f69.notion.site/function-vs-arrow-function-2f8b011f46514796868a23bd805f6697)

[참고한 동영상](https://www.youtube.com/watch?v=LPEwb5plEoU&t=16s&ab_channel=FE%EC%9E%AC%EB%82%A8)