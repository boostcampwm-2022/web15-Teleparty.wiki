## 문제 상황
1. ncp 서버 인스턴스에서 node 18.12.1을 설치했더니 glibc 관련 에러가 발생하여
실행이 불가능 했었음
2. 검색을 하여 glibc 버전을 업데이트를 할려고 했으나 실패 [참고 블로그](https://jang8584.tistory.com/259)
3. 위 블로그가 CentOS 기준으로 되어 있어서 서버 OS를 CentOS로 변경하여 했으나
   같은 문제가 발생함

## 사실 수집 및 원인 추론
- 확인해보니 CentOS 7 버전, 우분투 18버전 부턴 Node 18 버전을 지원하지 않는다고 함 [블로그](https://velog.io/@shyuuuuni/node-libx8664-linux-gnulibc.so.6-version-GLIBC2.28-not-found-required-by-node-%EC%97%90%EB%9F%AC-%ED%95%B4%EA%B2%B0-%EC%82%AC%EB%A1%80)
- 그래서 OS 버전을 변경 하려고 하니 ncp 에서는 최대 우분투 18, CentOS 7 까지 지원..

## 해결방법
- ncp를 포기할 수 없어서.. 노드 버전을 이전 LTS인 16.18.1 버전으로 변경함..

## 추가로 생각할 점?
- 저 glibc 가 뭐길래 지원을 안 하는 거지??