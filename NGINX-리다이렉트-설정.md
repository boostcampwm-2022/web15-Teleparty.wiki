## 문제상황

1. 정적파일 제공을 express가 아닌 NGINX로 변경함    
   → 배포할때 파일 이동 이슈로 인하여 변경함   
   또한 NGINX로 하면 굳이 파일을 이동할 필요가 없음   
  그리고 NGINX가 정적파일을 제공하는데 특화되어 있음
2. 기존에는 어떤 URL로 요청을 해도 무조건 랜딩페이지를 띄워줬음   
→ 근데 NGINX로 변경을 하니 잘못된 URL이거나 게임 진행 페이지로 이동이 됨
3. 그래서 요구사항으로 잘못된 URL로 접속했을 경우 루트 경로(랜딩페이지)로 리다이렉트 해주기로 함
4. 근데 잘 안됐음 ..

## 해결 과정

- 이상하게 /room 으로 이동한 경우 별다른 설정을 안했었는데 알아서 랜딩페이지로 리다이렉트됨
- 나머지는 빈화면이거나 /game 으로 이동할 경우 제시어 입력화면으로 이동함 ㄷㄷㄷ
- /room 만 정상적으로 동작되는 걸 보니 프론트엔드에서 처리를 해준 듯하여    
   코드를 보니 state에 roomId 가 없으면 랜딩페이지로 이동시키는 로직이 있음    
→ 이때  살짝 나머지 부분도 프론트엔드에 해달라고 할려다가 그래도 백엔드 개발자 지망자인데 해결해보자라는 마음을 다시 가지게 됨 ㅋㅋㅋㅋㅋㅋㅋ

```tsx

// sites-available/default 파일
location / {
  root // 배포 파일 경로....
  index index.html index.html;
  try_files $uri $uri/ /index.html;
}  // 대충 이런식으로 되어 있었음
```

- 각각의 설정 내용이 어떤 의미인지 잘 몰라서 확인해봄
- **location** 은 서버에서 웹사이트의 특정 위치를 조작하는데 쓰이는 블록
    - location 블럭에서는 패턴 정규식으로 처리할 URL를 정의할 수 있음
    - 참고로 NGINX는 가장 구체적인 매치에 대해 요청을 처리함
    - 우리설정파일의 경우 / 뒤에 뭐가 오든 간에 다 location / 블럭에서 처리함
- **root** 는 NGINX가 파일을 찾을 경로
- **index** 는 요청에 파일명이 없은 경우 보여줄 파일 설정
    - 현재 설정 파일의 경우 index.html을 보여주고 없으면 index.html? ㅋㅋ 을 주고 이마저도 없으면 404 에러
- **try_files** 는 root에서 설정한  위치를 기준으로 존재하는 path를 rewirte 하는 명령어
    - try_files path1 path2 final 이런식으로 path1을 찾고 없으면 path2 … 다 없으면 final로
    - rewirte는 서버 내부에서 처리하고 url은 변경되지 않음
    - redirect는 URL 경로가 변경됨 (외부)

- 설정파일을 보니 try_files는 없어도 될 것같고 만약 404 일 경우 다시 / 경로로 리다이렉션하면 되지 않을까? 라는 생각을 가짐 ⇒ 했더니 성공?!!!

```tsx
location / {
  root /root/web15-Teleparty/packages/frontend/dist;
  index index.html index.html;
}
	
error_page 404 /error; // 404 일 경우 /error 이동

location =/error { // /error 로 완벽하게 일치할 경우 / 로 리다이렉트
  return 307 /;
}
```

### 작동화면 (성공?!!)

![nginx 테스트](https://user-images.githubusercontent.com/58547919/204847280-391f693b-b4c3-4cca-a563-0bd4ade87fef.gif)


### 여담

- 저번에 NGINX HTTPS 설정 적용하면서 NGINX 설정파일에 대해 잘 몰랐는데
이제야 알아봄..
- NGINX에 대해 좀 알아볼 필요가 있는 것 같음 → 특징이라던지, 작동원리?? 라던지