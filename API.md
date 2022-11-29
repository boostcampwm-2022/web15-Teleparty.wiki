# SOCKET - 캐치마인드


## 요약
### client -> server
|event|payload|설명
|------|---|---|
|[join](https://github.com/boostcampwm-2022/web15-Teleparty/wiki/API#join-%EC%9D%B4%EB%B2%A4%ED%8A%B8)|닉네임, (방번호)|사용자가 접속했을 때 발생|
|[mode-change](https://github.com/boostcampwm-2022/web15-Teleparty/wiki/API#mode-change-%EC%9D%B4%EB%B2%A4%ED%8A%B8)|게임 모드|방장이 게임 모드를 변경했을 때 발생|
|[game-start](https://github.com/boostcampwm-2022/web15-Teleparty/wiki/API#game-start-%EC%9D%B4%EB%B2%A4%ED%8A%B8)|게임 모드| 게임 시작 버튼을 눌렀을 때 발생|
|[chatting](https://github.com/boostcampwm-2022/web15-Teleparty/wiki/API#chatting-%EC%9D%B4%EB%B2%A4%ED%8A%B8)|피어id, 메세지| 채팅을 보냈을 때 발생|
|[input-keyword](https://github.com/boostcampwm-2022/web15-Teleparty/wiki/API#input-keyword-%EC%9D%B4%EB%B2%A4%ED%8A%B8)|제시어|제시어를 설정하고 보냈을 때 발생|
|[round-ready](https://github.com/boostcampwm-2022/web15-Teleparty/wiki/API#round-ready-%EC%9D%B4%EB%B2%A4%ED%8A%B8)||다음 라운드 버튼을 눌렀을 때 발생|

###
### server -> client
|event|payload|설명
|------|---|---|
|[new-join](https://github.com/boostcampwm-2022/web15-Teleparty/wiki/API#join-%EC%9D%B4%EB%B2%A4%ED%8A%B8)|플레이어 인터페이스(아래참조)|사용자가 접속했을 때 원래 방에 있던 사람에게|
|[join](https://github.com/boostcampwm-2022/web15-Teleparty/wiki/API#join-%EC%9D%B4%EB%B2%A4%ED%8A%B8)| 룸 번호, 플레이어 인터페이스 리스트|사용자가 접속했을 때 들어온 사용자에게|
|[mode-change](https://github.com/boostcampwm-2022/web15-Teleparty/wiki/API#mode-change-%EC%9D%B4%EB%B2%A4%ED%8A%B8)|게임 모드|방장이 게임모드 변경 시 방의 모든 사용자에게|
|[game-start](https://github.com/boostcampwm-2022/web15-Teleparty/wiki/API#game-start-%EC%9D%B4%EB%B2%A4%ED%8A%B8)|게임모드, 총 라운드, 라운드 정보(아래참조)| 방장이 게임 시작을 눌렀을 때 방의 모든 사용자에게|
|[chatting](https://github.com/boostcampwm-2022/web15-Teleparty/wiki/API#chatting-%EC%9D%B4%EB%B2%A4%ED%8A%B8)|피어번호, 메세지| 채팅이 보내졌을 때 방의 모든 사람에게|
|[draw-start](https://github.com/boostcampwm-2022/web15-Teleparty/wiki/API#input-keyword-%EC%9D%B4%EB%B2%A4%ED%8A%B8)|현재 턴 플레이어| 제시어 설정이 완료되었을 때 모든 사람에게|
|[round-end](https://github.com/boostcampwm-2022/web15-Teleparty/wiki/API#round-end-%EC%9D%B4%EB%B2%A4%ED%8A%B8)|맞춘사람, 점수 리스트, 게임 끝 여부| 타이머가 종료되거나 정답을 맞췄을 때 방의 모든 사용자에게|
|[round-ready](https://github.com/boostcampwm-2022/web15-Teleparty/wiki/API#round-ready-%EC%9D%B4%EB%B2%A4%ED%8A%B8)|완료 신호를 보낸 사람|다음라운드 버튼을 눌렀을 때 방의 모든 사용자에게| 
|[round-start](https://github.com/boostcampwm-2022/web15-Teleparty/wiki/API#round-start-%EC%9D%B4%EB%B2%A4%ED%8A%B8)|라운드 정보(아래참조)|모든사람이 다음 라운드 버튼을 눌렀을 때 모든 사용자에게|
|[error](https://github.com/boostcampwm-2022/web15-Teleparty/wiki/API#error-%EC%9D%B4%EB%B2%A4%ED%8A%B8)|메시지(아래참조)| 로직을 처리하는 도중 예외상황이 발생했을 때  발생 시킨 사람한테 |


### join 이벤트
- 설명
   - 새로운 플레이어가 접속했을 때 발생
   - 방 번호를 같이 보낼 경우 해당 방으로 참가 -> 방 번호가 유효하지 않은 경우 새로운 방으로 접속
   - 현재 방에 있는 모든 플레이어에게 업데이트된 플레이어 전송
   - 자신에게는 모든 플레이어 리스트 전송
- 요청 예시
```jsx
{
  userName:string, 
  avata: string, 
  roomId: string | null
}
```

- 응답 예시

**플레이어 인터페이스**
```
interface Player {
  peerId: string;
  userName: string;
  avataURL: string;
  isHost: boolean;
  isMicOn: boolean;
}
```
이미 방에 있던 사람 new-join
```
Player
```
새로 들어온 사람 join
```jsx
{
  roomId: string
  players: Player[]
}
```


### mode-change 이벤트
- 설명
   - 방 화면에서 게임을 선택했을 때 발생하는 이벤트
   - 같은 방의 다른 모든 사용자들에게 전달

- 요청 예시
```jsx
{
  gameMode: string
}
```
- 응답 예시
```jsx
{
  gameMode: string
}
```

### game-start 이벤트
- 설명
   - 방 화면에서 게임을 선택하고 게임시작 버튼을 눌렀을 때 발생
   - 같은 방의 다른 모든 사용자에게 전달

CatchMindRoundInfo 인터페이스
```
{
  roundTime: number
  currentRound: number
  turnPlayer: string (peerId와 같음)
}
```

- 요청 예시
```jsx
{
  gameMode: string
}
```
- 응답 예시
```jsx
{
  gameMode: string
  totalRound: number
  roundInfo : CatchMindRoundInfo
}
```

###  chatting 이벤트
- 설명
   - 채팅을 전송했을 때 발생하는 이벤트
   - 같은 방의 다른 모든 사용자들에게 전달
   - 게임 플레이 중에는 정답을 맞추는 용도로 사용가능

- 요청 예시
```jsx
{
  peerId:string
  message: string
}
```
- 응답 예시
```jsx
{
  peerId: string
  message: string
}
```


###  input-keyword 이벤트
- 설명
   - 제시어를 설정하고 완료 버튼을 누르면 발생하는 이벤트
   - 같은 방의 다른 모든 사용자들에게 현재 턴 플레이어 전달
   - 응답으로 draw-start 이벤트 발생

- 요청 예시
```jsx
{
  keyword: string
}
```
- 응답 예시
```jsx
{
  turnPlayer: string (peerId와 같음)
}
```

###  round-end 이벤트
- 설명
   - 제시어를 맞추거나 timeout되었을 때 발생
   - 같은 방의 다른 모든 사용자들에게 해당 라운드 정보 전달

- 응답 예시
```jsx
{
  roundWinner: string(peerId와 같음) | null(타이머 종료시)
  playerScoreList: { peerId:  string, score: number}[] (플레이어 전체)
  isLastRound: boolean
}
```



###  round-ready 이벤트
- 설명
   - 라운드 종료 후 다음 라운드로 이동 버튼을 클릭하면 발생
   - 같은 방의 다른 모든 사용자들에게 누른 사람의 정보 전달
   - 모든 방 사용자가 ready하면 round-start 이벤트 발생

- 요청 예시
```jsx
```

- 응답 예시
```jsx
{
  peerId: string 
}
```

###  round-start 이벤트
- 설명
   - 모든 방 사용자가 ready하면 round-start 이벤트 발생
   - 모든 방 사용자에게 다음라운드 정보 전달

- 응답 예시
```jsx
{
   roundInfo : CatchMindRoundInfo
}
```

###  error 이벤트
- 설명
   - 서버에서 처리하던 도중 예외상황이 발생했을 경우

- 응답 예시
```jsx
{
   message: "이미 입장하였습니다."
}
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