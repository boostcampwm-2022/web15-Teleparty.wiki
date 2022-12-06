# monorepo 환경에서 husky를 이용한 린팅 적용하기

## 발단

- `npm run lint-fix` 명령어를 돌리지 않고 커밋, 푸시, PR을 날렸을 때, 팀원들이 작업해준 Github Actions 의 린트 테스트에 실패하며 머지를 못하게한다!!(아주 훌륭하다)
- 하지만, 명령어 한줄 치는걸 계속 까먹고, 린트 테스트를 통과하기 위해 다시 코드로 돌아와 명령어를 입력한 후 다시 커밋해야하는데, 이는 매우 귀찮은 일이다… 심지어 커밋 로그로도 남는다.
- 자동화할 수 없을까? → husky를 발견!

## husky + lint-staged를 이용한 pre-commit 훅 적용하기

1. 설치

```bash
npx husky-init && npm install
```

1. 다른사람이 우리의 프로젝트를 받아 npm install을 실행시켰을 때 husky install 명령어를 실행시키게 하기

```js
// package.json
"scripts": {
  "prepare": "husky install",
}
```

1. lint-staged 설치

```shell
npm i -D lint-staged
```

1. package.json의 lint-staged에 커밋 전 실행할 명령어들을 추가하기

```js
{
  "scripts": {
    ...
  }
  "lint-staged": {
    "*.{ts,tsx}": [
      "prettier --write",
      "eslint --fix"
    ]
  }
}
```

## 음… 모노레포인데 어떤 .eslintrc 파일이 적용되는거지?

- 문제가 발생했다. 우리 프로젝트는 하나의 리포지토리에 프론트엔드, 백엔드 각각의 패키지가 있는 상태였다.
- 프론트, 백 서로 다른 `.eslintrc`파일을 사용하고 있는데, 이를 각각 적용시켜야한다!!
- 다행히 `lint-staged` 공식 문서에서 해당 내용을 찾을 수 있었다. [해당 링크](https://github.com/okonet/lint-staged#how-to-use-lint-staged-in-a-multi-package-monorepo)# 

```js
// When running, lint-staged will always use the configuration closest to a staged file,
// so having separate configuration files makes sure linters do not "leak" into other packages.

// ./packages/frontend/.lintstagedrc.json
{ "*.js": "eslint --fix" }
```

- 모든 패키지(frontend, backend, shared)에 `.lintstagedrc.json` 파일을 각각 써주는 것으로 해결!

```js
// ./packages/frontend/.lintstagedrc.json
// ./packages/backend/.lintstagedrc.json
// ./packages/shared/.lintstagedrc.json
{ "*.{ts,tsx}": ["prettier --write", "eslint --fix"] }
```

## 개인적인 생각

- 공식 문서에 저런 디테일한 내용까지 써져있을 것이라 생각을 못하고, 한참을 고민하고 검색했다. 저렇게 쉽게 해결될 것이라 생각 못했는데…
- 어떤 기술을 새로 배우거나 빠르게 적용해야할 때, 공식 문서를 멸시하면 안될 것 같다. 한번 데이고나니 공식 문서의 소중함을 알게 된 것 같다.