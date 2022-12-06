## WebRTC란 무엇일까?

- Web Real-Time Communication의 약자
- 웹 애플리케이션과 사이트가 **중간자 없이** 브라우저 간 오디오, 영상, 임의의 데이터를 교환할 수 있도록 하는 기술
- 따로 설치가 필요없이 JavaScript API로 제공됨

### 장점

- 저지연
- 소프트웨어 설치 불필요

### 단점

- 크로스 브라우징 문제
- 서버 필요

## WebRTC에서 서버가 하는 일

- 시그널링이라 불리는 클라이언트간의 통신을 연결하기 위한 메타데이터 교환 서버
- NAT 및 방화벽 대응을 위한 서버

### 시그널링

- 두 클라이언트가 WebRTC 연결을 하기 위해 사전에 데이터를 주고받는 동작
- 세가지의 정보를 교환한다
    - 세션 제어 메시지: 통신을 초기화하거나 닫고, 오류를 보고
    - 네트워크 구성: 외부세계의 컴퓨터 IP주소(Public IP)와 포트
    - 미디어 기능: 클라이언트단의 해상도와 코덱 정보
- JSEP 프로토콜로 구현됨
- 이때 교환하는 정보가 SDP

### ICE 프로토콜

- 브라우저가 peer간 연결이 가능하게 해주는 프로토콜
- 방화벽 통과
- 단말에 IP가 없는 경우 유일한 주소값 할당
- 라우터가 peer간 직접 연결을 허용하지 않을 경우 데이터를 중계
- 즉, 단순한 peer간 연결로 생기는 다양한 문제를 해결하기 위한 기술
- ICE는 이러한 작업을 수행하기 위해 STUN, TURN 서버를 사용한다.

### NAT??

- Private IP를 Public IP로 1대1 대응시켜 변환하는 장치
- WebRTC 통신은 Public IP가 필요한데, 클라이언트는 Private IP밖에 모르기 때문에 문제가 된다.

## STUN, TURN

### STUN - **Session Traversal Utilities for NAT**

- 요청받은 메시지에 해당 클라이언트의 공인 IP 주소로 응답함.
- 두 단말이 같은 NAT환경에 있거나, Symmetric NAT로 동작하는 사설망 환경에서 사용할 수 없음.

### TURN - Traversal Using Relays around NAT

- Peer들이 직접 통신하지 않고, 릴레이 역할을 하는 서버를 경유하여 통신하도록 함
- 명백한 오버헤드 발생 = 최후의 수단으로 사용된다.


## ??? peerjs 예제보니까 socket id로만 연결하던데?

- peerjs 라이브러리를 이용하면, 공식적으로 제공되는 PeerServer를 이용하여 연결이 된다.
- 소스코드를 전부 읽기엔 시간이 부족하나, 공식 문서를 읽던 중 아래 문구를 발견했다.

> To broker connections, PeerJS connects to a PeerServer. Note that no peer-to-peer data goes through the server; The server acts only as a connection broker.
> 
- connection broker로 작동한다는 문구를 보아, 시그널링 + STUN 서버로 작동하는 것으로 추측된다.
- 또, id를 이용해 유저를 식별한다고 하므로, 랜덤으로 생성되는 socket id를 이용해 연결하면 충돌할 확률은 아주 낮을 것이다.
- 혹은 peerjs-server 오픈소스를 이용해 우리만의 WebRTC 연결 서버를 만들어볼 수도 있겠다.



## WebRTC 연결 구현 방식

![image](https://user-images.githubusercontent.com/62554964/205950936-f74ac80f-7c72-436b-9e67-fd3fe45fb7a6.png)



### Mesh

- peer간 연결
- 서버의 부하가 매우 적음(최초 시그널링시만 서버에 부하 발생)
- peer간의 직접 연결을 통해 실시간성 보장
- N:M 연결에서 클라이언트의 과부하가 급격히 증가한다(위의 그림을 보자)

### MCU

- 다수의 송출 미디어를 중앙 서버에서 혼합(muxing) 또는 가공(transcoding)하여 수신측으로 전달하는 중앙 서버 방식
- 서버와 클라이언트간의 peer를 연결
- 서버에서 하나의 peer로 데이터를 받으면 된다 → uplink, downlink가 1개씩
- 클라이언트 부하가 현저히 줄어듬
- 서버 부하가 심함
- 실시간성이 저해됨

### SFU

- 서버와 클라이언트간의 peer를 연결
- uplink는 1개, 상대의 수만큼의 downlink를 연결
- Mesh 방식보단 느리지만, 비슷한 수준의 실시간성 보장
- MCU 방식보다 클라이언트가 받는 부하가 증가, 서버가 받는 부하가 감소

[노션 링크](https://puzzled-dingo-f69.notion.site/WebRTC-f86b621eec334dc380d0701c716ef73c)