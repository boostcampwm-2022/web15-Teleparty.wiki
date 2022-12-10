## 동기

- 자바스크립트에서 제공하는 WebRTC API인 `RTCPeerConnection` 의 wrapper.
- WebRTC를 쉽게 사용할 수 있게 도와주는 라이브러리

## PeerJS가 도와주는 것

- 자체 ICE 서버(시그널링, STUN 서버) 제공
- 간단한 연결(id만으로 연결이 가능)
- 간단한 인터페이스(Peer, call)

[](https://peerjs.com/docs/#start)

## 공식 문서 정리!

- 프로젝트에 당장 필요없는 api나 options는 생략한 것도 있다.
- 빠르게 알아보자.

### Peer (constructor)

`const peer = new Peer([id], [options]);`

peer는 다른 peer들과 연결을 맺을 수 있다.

****id****

- id를 이용해 서로 연결할 수 있음.
- id는 alphanumeric character로 시작하고 끝나야하며, 중간엔 공백, -, _를 쓸 수 있다.

**************options**************

- key: PeerServer API key
- host: server host
- port: server port
- pingInterval: 기본값 5000
- path: self-hosted PeerSever로의 경로
- secure: SSL 이용시 true(기본 PeerServer는 SSL 지원 안함)
- config: RTCPeerConnection에 들어가는 설정
- debug: 디버그 모드(0, 1, 2, 3)

### peer.connect (method)

`const dataConnection = peer.connect(id, [options]);`

id를 이용해 연결 후, dataConnection을 받을 수 있다.

****id****

- peer.id를 이용하여 연결

### peer.call (method)

`const mediaConnection = peer.call(id, stream, [options]);`

id를 이용해 연결 후, mediaConnection을 받을 수 있다.

****id****

- peer.id를 이용하여 연결

************stream************

- 호출자가 전달할 media stream

### peer.on

`peer.on(event, callback);`

peer 이벤트 리스너를 등록할 수 있다.

**********event**********

- open - PeerServer와의 연결 성공시
- connection - peer와의 data connection이 이루어졌을 때
- call - 다른 peer가 call을 요청했을 때 발생
    - 콜백이 전달받을 mediaConnection을 이용해 응답.
    - `mediaConnection.answer([stream]);`
    - 그 후, stream event를 기다려야 한다.
- close - peer가 destroyed 되어 더이상 새로운 연결을 할 수 없을 때 발생
- disconnected - peer가 PeerServer에서 disconnected 되었을 때 발생. 기존의 연결은 유지되나, 새로운 연결을 추가할 수 없음.
- error - 에러 발생시

### peer.disconnect (method)

`peer.disconnect();`

PeerServer와의 커넥션을 끊는다. 기존의 커넥션은 유지된다.

### peer.reconnect (method)

`peer.reconnect();`

PeerServer와 재연결한다.

### peer.destroy (method)

`peer.destroy();`

서버와의 연결을 끊고, 모든 존재하는 연결들을 종료한다.

### DataConnection (class)

WebRTC의 DataChannel의 wrapper이다. peer.connect 혹은 connect 이벤트로 얻을 수 있다. 아래는 메서드의 리스트이다.

- 필요하면 정리하겠음.

### MediaConnection (class)

WebRTC의 media streams의 wrapper이다. peer.call혹은 call이벤트로 얻을 수 있다. 아래는 메서드의 리스트이다.

**********answer**********

- `mediaConnection.answer([stream],[options]);`
- call을 받았을 때, answer를 호출해야 연결이 된다.

**********close**********

- media connection을 종료한다.

****on****

- `mediaConnection.on(event, callback);`
- stream - peer가 stream을 추가했을 때 발생
- close - 연결되어있는 둘중 한명이 종료했을 때 발생
- error - 에러가 발생했을 때

[공식 문서](https://peerjs.com/)   
[노션 링크](https://puzzled-dingo-f69.notion.site/PeerJS-3314b48cba5a48338dd096793a4aff92)