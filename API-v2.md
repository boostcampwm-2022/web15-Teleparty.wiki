# Teleparty API

[이전 버전 링크](https://github.com/boostcampwm-2022/web15-Teleparty/wiki/API)

# SOCKET - 방(공통)

### Client → Server

| event | payload | 설명 |
| --- | --- | --- |
| [join](https://github.com/boostcampwm-2022/web15-Teleparty/wiki/API-v2#join-client) | 닉네임, 아바타Img, (방번호) | 새로운 플레이어가 방에 입장했을 때 발생 |
| [disconnect](https://github.com/boostcampwm-2022/web15-Teleparty/wiki/API-v2#disconnect-client) |  | 클라이언트 소켓 연결이 끊어졌을때 혹은 플레이어가 나갔을 때 발생 |
| [game-start](https://github.com/boostcampwm-2022/web15-Teleparty/wiki/API-v2#game-start-client) | 게임모드 | 게임을 시작할 때 발생 (어떤 모드를 선택했냐에 따라 서버에서 발생되는 이벤트 값이 달라짐) |
| [mode-change](https://github.com/boostcampwm-2022/web15-Teleparty/wiki/API-v2#mode-change-client) | 게임모드 | 모드를 변경했을 때 발생 |
| [chatting](https://github.com/boostcampwm-2022/web15-Teleparty/wiki/API-v2#chatting-client) | 메시지 | 채팅을 입력했을 때 발생 |

### Server → Client

| event | payload | 설명 |
| --- | --- | --- |
| [join](https://github.com/boostcampwm-2022/web15-Teleparty/wiki/API-v2#join-client) | 방번호, 게임모드, 접속한 플레이어 정보 | 새로운 플레이어가 방에 입장했을 때 발생 |
| [new-join](https://github.com/boostcampwm-2022/web15-Teleparty/wiki/API-v2#join-client) | 플레이어아이디, 닉네임, 아바타URL, 방장여부, 마이크 상태 | 방에 들어와 있는 사람에게 새로운 플레이어가 접속했다고 알려줄 때 발생 |
| [mode-change](https://github.com/boostcampwm-2022/web15-Teleparty/wiki/API-v2#mode-change-client) | 게임 모드 | 방장이 게임 모드를 변경했을 때 발생 |
| [chatting](https://github.com/boostcampwm-2022/web15-Teleparty/wiki/API-v2#chatting-client) | 메시지 | 플레이어가 채팅을 입력했을 때 발생 |
| [player-quit](https://github.com/boostcampwm-2022/web15-Teleparty/wiki/API-v2#disconnect-client) | 나간사람 아이디, 새로운 방장 | 플레이어가 방에서 나갔을 때 발생 |
| [error](https://github.com/boostcampwm-2022/web15-Teleparty/wiki/API-v2#error-server) | 에러 메시지 | 서버에서 로직을 처리하던 도중 에러가 생겼을 때 발생 |

## join (Client)

- 새로운 플레이어가 방에 입장했을 때 요청

### 요청 데이터

```tsx
{
  userName: string,
  avatar: string,
  roomId? : string
}
```

### 응답 이벤트

- 접속한 플레이어 : join

```tsx
interface PlayerInfo {
  peerId: string;
  userName: string;
  avatarURL: string;
  isHost: boolean;
  isMicOn: boolean;
}

{
  roomId: string;
  gameMode: "CatchMind" | "Garticphone";
  players: PlayerInfo[];
  
}
```

- 기존에 같은방에 접속한 플레이어 : new-join

```tsx
{
  peerId: string;
  userName: string;
  avatarURL: string;
  isHost: boolean;
  isMicOn: boolean;
}
```
<br><br>

## disconnect (Client)

- 플레이어가 연결이 끊어졌을 때 발생

### 요청 데이터 (없음)

### 응답 이벤트: player-quit

```tsx
{
  peerId: string;
  nextHost: string;
}
```
<br><br>
## game-start (Client)

- 방장이 게임을 시작했을 때 발생

### 요청 데이터

```tsx
{
  gameMode: "CatchMind" | "Garticphone";
}
```

### 응답 이벤트 : game-start

- 선택한 모드가 `CatchMind` 일 때

```tsx
interface CatchMindInfo {
  roundTime: number;
  currentRound: number;
  turnPlayer: string;
}

{
  totalRound: number;
  roundInfo: CatchMindInfo;
}
```

- 선택한 모드가 `Garticphone` 일 때

```tsx
interface GarticRoundInfo {
  roundTime: number;
  currentRound: number;
}

{
  gameMode: "Garticphone";
  totalRound: number;
  roundInfo: GarticRoundInfo;
}
```
<br><br>
## mode-change (Client)

- 방장이 게임 모드를 변경했을 때 발생

### 요청 데이터

```tsx
{
  gameMode: "CatchMind" | "Garticphone";
}
```

### 응답 이벤트 : mode-change

```tsx
{
  gameMode: "CatchMind" | "Garticphone";
}
```
<br><br>
## chatting (Client)

- 플레이어가 채팅을 했을 때 발생

### 요청 데이터

```tsx
{
  message: string;
}
```

### 응답 이벤트: chatting

```tsx
{
  message: string;
}
```
<br><br>
## error (Server)

- 서버에서 에러가 발생했을 때 발생
### 응답 데이터

```tsx
{
  message: string;
}
```
<br><br><br><br>
# SOCKET - 퀴즈 모드

### Client → Server

| event | payload | 설명 |
| --- | --- | --- |
| [input-keyword](https://github.com/boostcampwm-2022/web15-Teleparty/wiki/API-v2#input-keyword-client) | 제시어 | 턴 플레이어가 제시어를 입력했을 때 발생 |
| [chatting](https://github.com/boostcampwm-2022/web15-Teleparty/wiki/API-v2#chatting-client-1) | 메시지 | 정답을 입력할 때 발생 |
| [round-ready](https://github.com/boostcampwm-2022/web15-Teleparty/wiki/API-v2#round-ready-client) |  | 라운드가 끝나고 다음 라운드로 넘어갈 준비를 하였을 때 발생 |
| [quit-game](https://github.com/boostcampwm-2022/web15-Teleparty/wiki/API-v2#quit-game--client) |  | 게임이 종료되고 방으로 이동할 때 발생 |

### Server → Client

| event | payload | 설명 |
| --- | --- | --- |
| [draw-start](https://github.com/boostcampwm-2022/web15-Teleparty/wiki/API-v2#input-keyword-client) | 턴플레이어 아이디 | 턴 플레이어가 제시어 입력을 완료했을 때 발생 |
| [round-end](https://github.com/boostcampwm-2022/web15-Teleparty/wiki/API-v2#round-end-server) | 정답자 아이디, 제시어, 플레이어 점수정보, 마지막라운드 여부 | 플레이어가 제시어를 맞추거나 제한시간이 끝날때까지 아무도 제시어를 맞추지 못했을 때 발생 |
| [round-start](https://github.com/boostcampwm-2022/web15-Teleparty/wiki/API-v2#round-ready-client) | 제한시간, 현재라운드, 턴플레이어 아이디 | 모든 플레이어가 준비가 되었을 때 발생 |
| [quit-game](https://github.com/boostcampwm-2022/web15-Teleparty/wiki/API-v2#quit-game--client) | 플레이어 아이디 | 게임이 종료되고 플레이어가 방으로 이동했을 때 혹은 게임 중간에 플레이어가 나갔을 때 발생 |   

<br><br>
## input-keyword (Client)

- 턴 플레이어가 제시어를 입력을 완료했을 때 발생

### 요청 데이터

```tsx
{
  keyword: string;
}
```

### 응답 이벤트: draw-start

```tsx
{
  roomId: string;
  turnPlayer: string;
}
```
<br><br>
## chatting (Client)

- 플레이어가 정답을 입력하였을 때 발생

### 요청 데이터

```tsx
{
  message: string;
}
```

### 응답 이벤트

- 입력한 값이 제시어 일 경우 : `round-end`

```tsx
{
  roundWinner: string | null;
  suggestedWord: string;
  playerScoreMap: { [K: string]: number };
  isLastRound: boolean;
}
```

- 게임 상태가 아니거나 제시어가 아닌 경우 : `chatting`

```tsx
{
  message: string;
}
```
<br><br>
## round-end (Server)

- 플레이어가 정답을 맞췄거나 제한 시간이 끝날때까지 아무도 제시어를 맞추지 못했을 때 발생

### 응답 데이터

```tsx
{
  roundWinner: string | null;
  suggestedWord: string;
  playerScoreMap: { [K: string]: number };
  isLastRound: boolean;
}
```
<br><br>
## round-ready (Client)

- 플레이어가 다음 라운드로 넘어갈 준비가 되었을 때 발생

### 요청 데이터 (없음)

### 응답 이벤트

- 아직 모든 플레이어가 완료하지 않았을 때 : `round-ready`

```tsx
{
  peerId: string;
}
```

- 모든 플레이어가 완료했을 때 : `round-start`

```tsx
{
  roundTime: number;
  currentRound: number;
  turnPlayer: string;
}
```
<br><br>
## quit-game  (Client)

- 게임도중 플레이어가 나가거나 게임이 종료된 후 방으로 이동하였을 때 발생

### 요청 데이터 (없음)

### 응답 이벤트 quit-game

```tsx
{
  peerId: string;
}
```
<br><br><br><br>
# SOCKET - 릴레이 모드

### Client → Server

| event | payload | 설명 |
| --- | --- | --- |
| [input-keyword](https://github.com/boostcampwm-2022/web15-Teleparty/wiki/API-v2#input-keyword-client-1) | 제시어 | 플레이어가 제시어를 입력 완료했을 때 발생 |
| [keyword-cancel](https://github.com/boostcampwm-2022/web15-Teleparty/wiki/API-v2#keyword-cancel-client) |  | 플레이어가 제시어 입력 완료를 취소할 때 발생 |
| [draw-input](https://github.com/boostcampwm-2022/web15-Teleparty/wiki/API-v2#draw-input-client) | 그림 데이터 | 플레이어가 그림 그리기를 완료했을 때 발생 |
| [draw-cancel](https://github.com/boostcampwm-2022/web15-Teleparty/wiki/API-v2#draw-cancel-client) |  | 플레이어가 그림 그리기 완료를 취소했을 때 발생 |
| [request-album](https://github.com/boostcampwm-2022/web15-Teleparty/wiki/API-v2#request-album-client) |  | 게임이 종료되고 플레이어의 앨범을 요청할 때 발생 |
| [quit-game](https://github.com/boostcampwm-2022/web15-Teleparty/wiki/API-v2#quit-game-client) |  | 게임이 종료되고 방으로 이동할 때 발생 |

### Server → Client

| event | payload | 설명 |
| --- | --- | --- |
| [input-keyword](https://github.com/boostcampwm-2022/web15-Teleparty/wiki/API-v2#input-keyword-client-1) | 플레이어 아이디 | 게임이 시작되고 제시어를 입력할때 발생 |
| [keyword-cancel](https://github.com/boostcampwm-2022/web15-Teleparty/wiki/API-v2#keyword-cancel-client) | 플레이어 아이디 | 제시어 입력을 취소했을 때 발생 |
| [draw-input](https://github.com/boostcampwm-2022/web15-Teleparty/wiki/API-v2#draw-input-client) | 플레이어 아이디 | 플레이어가 그림 그리기를 완료했을 때 발생 |
| [draw-cancel](https://github.com/boostcampwm-2022/web15-Teleparty/wiki/API-v2#draw-cancel-client) | 플레이어 아이디 | 플레이어가 그림 그리기 완료를 취소했을 때 발생 |
| [time-out](https://github.com/boostcampwm-2022/web15-Teleparty/wiki/API-v2#time-out-server) |  | 시간이 종료되었을 때 발생 |
| [draw-start](https://github.com/boostcampwm-2022/web15-Teleparty/wiki/API-v2#input-keyword-client-1) | 제시어, 그림, 제한시간, 현재 라운드 | 모든 플레이어가 제시어입력을 완료했을 때 발생 |
| [keyword-input-start](https://github.com/boostcampwm-2022/web15-Teleparty/wiki/API-v2#draw-input-client) | 제시어, 그림, 제한시간, 현재 라운드 | 모든 플레이어가 그림그리기를 완료했을 때 발생 |
| [game-end](https://github.com/boostcampwm-2022/web15-Teleparty/wiki/API-v2#game-end-server) |  | 모든 라운드가 종료되었을 때 발생 |
| [album](https://github.com/boostcampwm-2022/web15-Teleparty/wiki/API-v2#request-album-client) | 플레이어아이디(앨범주인), 마지막여부, 입력플레이어, 키워드, 이미지  | 앨범 데이터를 요청했을 때 발생 |
| [quit-game](https://github.com/boostcampwm-2022/web15-Teleparty/wiki/API-v2#quit-game-client) | 플레이어아이디 | 플레이어가 방으로 이동했거나 게임을 나갔을 때 발생 |   

<br><br>
## input-keyword (Client)

- 플레이어가 제시어를 입력 완료했을 때 발생

### 요청 데이터

```tsx
{
  keyword: string; 
}
```

### 응답 이벤트

- 아직 모든 플레이어가 완료하지 않았을 때 : `input-keyword`

```tsx
{
  peerId: string;
}
```

- 모든 플레이어가 완료하였을 때 : `draw-start`

```tsx
interface GarticRoundInfo {
  roundTime: number;
  currentRound: number;
}

{
  keyword: string;
  img: null
  roundInfo: GarticRoundInfo;
}
```
<br><br>
## keyword-cancel (Client)

- 플레이어가 제시어 입력 완료를 취소할 때 발생

### 요청 데이터 (없음)

### 응답 이벤트: keyword-cancel

```tsx
{
  peerId: string;
}
```
<br><br>
## time-out (Server)

- 제한 시간이 끝났음에도 아직 입력완료를 하지 않은 플레이어가 있는 경우 발생

### 응답 데이터 (없음)
<br><br>
## draw-input (Client)

- 플레이어가 그림 그리기를 완료했을 때 발생

### 요청 데이터

```tsx
{
  img: string;
}
```

### 응답 이벤트

- 아직 모든 플레이어가 그림 그리기를 완료하지 않았을 때 : `draw-input`

```tsx
{
  peerId: string;
}
```

- 모든 플레이어가 그림 그리기를 완료했을 때 : `keyword-input-start`

```tsx
interface GarticRoundInfo {
  roundTime: number;
  currentRound: number;
}

{
  img: string;
  roundInfo: GarticRoundInfo;
}
```
<br><br>
## draw-cancel (Client)

- 플레이어가 그림 그리기 완료를 취소할 때 발생

### 요청 데이터 (없음)

### 응답 이벤트: draw-cancel

```tsx
{
  peerId: string;
}
```
<br><br>
## game-end (Server)

- 모든 라운드가 종료되었을 때 발생

### 응답 데이터 (없음)
<br><br>
## request-album (Client)
 
- 모든 라운드가 종료되고 앨범 데이터를 요청할 때 발생

### 요청 데이터 (없음)

### 응답 이벤트 : album

```tsx
interface AlbumData {
  peerId: string;
  keyword?: string | null;
  img?: string | null;
}

{
  peerId: string;
  isLast: boolean;
  result: AlbumData []
}
```
<br><br>
## quit-game (Client)

- 게임이 종료되고 방으로 이동하였거나 게임에서 나갔을 때 발생

### 요청 데이터 (없음)

### 응답 이벤트 quit-game

```tsx
{
  peerId: string
}
```