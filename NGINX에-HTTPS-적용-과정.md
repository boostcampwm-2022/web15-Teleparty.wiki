## 문제 상황
1. ncp 서버에서 NGINX를 설치하고 SSL 인증서를 발급 받고 적용함 [nginx certbot으로 SSL 인증서 발급 및 HTTPS 적용](https://gist.github.com/woorim960/dda0bc85599f61a025bb8ac471dfaf7a)
2. HTTPS가 적용되는 것을 확인하고 만들어둔 express와 연결하여 프록시 서버 설정을 할려고 함
3. 예시에 따라 `/etc/nginx/sites-available/default`를 수정하여 프록시 서버 설정을 함 [nginx express 연동](https://deokisys.github.io/%EC%9B%B9/2021/11/10/nginx%EA%B0%84%EB%8B%A8-express%EC%97%B0%EB%8F%99.html)
4. 근데 접속을 하니 404 NOT_FOUND 가 뜸..

## 사실 수집 및 원인 추론
- 서버가 켜져 있음에도 불구하고 404가 뜸
- try_files $uri $uri/ =404 때문
- root 폴더 내에 url에 대한 폴더가 있는지 확인하고 없으면 404 에러를 발생하는 내용
- 우리가 요청했던 url은 정적 파일이 아니라 서버의 api주소였기에 파일이 없으므로 404 에러가 발생했던 것 [참고 내용](https://velog.io/@pinot/nginx-%ED%8F%AC%ED%8A%B8%ED%8F%AC%EC%9B%8C%EB%94%A9%EC%97%90-%EB%8C%80%ED%95%98%EC%97%AC-%EC%95%8C%EC%95%84%EB%B3%B4%EC%9E%90)

## 해결방법
```
server {
 location / {
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header Host $http_host;
    proxy_set_header X-NginX-Proxy true;
    proxy_pass http://127.0.0.1:8000; 
    proxy_redirect off;
   # try_files $uri $uri/ =404;  이걸 지워주니 작동함
 }
}
```

## 추가로 알아보면 좋을점?
- 무작정 NGINX를 써서 사용하기 보단 어떤 원리로 돌아가는지 알아보는 것이 좋을듯함