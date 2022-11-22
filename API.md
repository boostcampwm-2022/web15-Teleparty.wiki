# SOCKET - 캐치마인드


## 요약
### client -> server
|event|payload|설명
|------|---|---|
|join|닉네임, (방번호)|사용자가 접속했을 때 발생|


###
### server -> client
|event|payload|설명
|------|---|---|
|join|해당 방에 있는 플레이어 정보리스트|접속한 방에 있는 모든 플레이어에게 플레이어 리스트 전송|


### join 이벤트
- 설명
   - 새로운 플레이어가 접속했을 때 발생
   - 방 번호를 같이 보낼 경우 해당 방으로 참가 -> 방 번호가 유효하지 않은 경우 새로운 방으로 접속
   - 현재 방에 있는 모든 플레이어에게(자신포함) 업데이트된 플레이어 리스트 전송
- 요청 예시
```jsx
{
  userName: string,
  roomId: string
}
```
- 응답 예시
```jsx
[
  {
    userName: string,
    userId : string,
    avata: string,
    score: number
  },
  {
    userName: string,
    userId : string,
    avata: string,
    score: number
  }
]
```

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br><br>
<br>

* * *

# SOCKET - 그림판 (안쓰는 API)

```jsx
{ // 그림 객체 (밑에서 말하는 "그림객체" 의 구조)
  id: string,
  color: string,
  transparency: number,
  type: string,
  lineWidth: number,
  points: [{
    x: number,
     y: number
  }]
     
}

{ // 그림 좌표 값 (밑에서 말하는 "그림 좌표 값" 의 형태)
  id: string,
  point:{
    x: number,
    y: number
  }
}

{ // 에러 메시지 (밑에서 말하는 "에러 메시지" 의 형태)
  type:"해당 이벤트 이름-fail",
  message: "에러 메시지"
}
```

## 요약
### client -> server
|event|payload|설명
|------|---|---|
|login|(필요없음)|새로운 사용자 혹은 새로고침을 했을 경우 발생|
|draw-start| 그림 객체 |새로운 그림을 그리기를 시작했을 때 발생|
|drawing-add|그림 좌표 값 |그림을 그리고 있을 때 발생|
|drawing-modify|그림 좌표 값|이전 좌표와 현재 좌표의 각도가 일정 수준 이하 일 때 발생|

### server -> client
|event|payload|설명
|------|---|---|
|login|그림객체로 이루어진 배열|현재까지의 그림 객체의 정보를 전송 |
|draw-start|그림객체|현재 새로 생성된 그림 객체의 정보를 전송|
|drawing-add|그림 좌표 값|현재 그림을 그리고 있는 객체의 좌표 값을 전송|
|drawing-modify|그림 좌표 값|현재 그림을 그리고 있는 객체의 좌표 값을 전송|
|error|에러 메시지|서버에서 처리 과정 중 에러가 발생했을 때 메시지를 전송|

## 상세 설명
### login 이벤트
- 설명
   - 새로운 사용자 혹은 새로고침을 했을 경우 발생
   - 서버는 현재까지 그려진 그림 데이터를 전송
- 요청 예시
```jsx
// 요청 데이터 없음
```
- 응답 예시
```jsx
[
  {
    id: "123",
    color: "red",
    transparency: 0.59,
    type: "line",
    lineWidth: "1",
    points: [
      {
        x: 1,
        y: 2,
      },
      {
        x: 9,
        y: 1,
      },
    ],
  },
  {
    id: "456",
    color: "blue",
    transparency: 0.11,
    type: "line",
    lineWidth: "2",
    points: [
      {
        x: 9,
        y: 10,
      },
      {
        x: 100,
        y: 50,
      },
    ],
  }
  
];
```

### draw-start 이벤트
- 설명
   - 사용자가 그림을 그리기 시작했을 때 발생
   - 서버는 그림 데이터를 받아서 저장하고 해당 데이터 전송
- 요청 예시
```jsx
{
  id: "123",
  color: "red",
  transparency: 0.59,
  type: "line",
  lineWidth: "1",
  points: [
    {
      x: 1,
      y: 2,
    },
    {
      x: 9,
      y: 1,
    },
  ],
}
```
- 응답 예시
```jsx
{
  id: "123",
  color: "red",
  transparency: 0.59,
  type: "line",
  lineWidth: "1",
  points: [
    {
      x: 1,
      y: 2,
    },
    {
      x: 9,
      y: 1,
    },
  ],
}
```

### draw-add 이벤트
- 설명
   - 사용자가 그림을 그리고 있을 때 발생
   - 서버는 해당 id에 해당하는 객체에 좌표값을 저장하고 다시 전송
   - 만약 해당하는 id를 못 찾을 경우 error 이벤트 발생
- 요청 예시
```jsx
{
  id:"123132",
  point:{
    x:1,
    y:2
  }
}
```
- 응답 예시
```jsx
{
  id:"123132",
  point:{
    x:1,
    y:2
  }
}
```

### draw-modify 이벤트
- 설명
   - 사용자가 그림을 그리고 있을 때 이전 좌표와 현재 좌표의 각도가 일정 수준 이하일 때 발생
   - 서버는 해당 id에 해당하는 객체에 좌표 값을 저장하고 다시 전송
   - 만약 해당하는 id를 못 찾을 경우 error 이벤트 발생
- 요청 예시
```jsx
{
  id:"123132",
  point:{
    x:1,
    y:2
  }
}
```
- 응답 예시
```jsx
{
  id:"123132",
  point:{
    x:1,
    y:2
  }
}
```

### error 이벤트
- 설명
   - 서버에서 draw-add, draw-modify 처리 중 에러가 발생했을 때 발생
   - 해당 실패 이벤트의 이름과 함께 메시지 전송
- 요청 예시
```jsx
// 없음
```
- 응답 예시
```jsx
{
  type: “draw-modify-fail”,
  message: “해당하는 id의 객체가 존재하지 않습니다.”
}
```