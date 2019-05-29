## CI/CD - Travis CI

- [Build Script](https://github.com/gloriaJun/react-realworld-example-app/blob/master/.travis.yml)
- https://travis-ci.com/gloriaJun/react-realworld-example-app

## Code Quality - Codacy

- CI 도구 연동을 하지 않고, 아래의 링크에서 코드 품질을 체크하고자 하는 프로젝트를 설정
    - https://app.codacy.com/wizard/projects
- https://app.codacy.com/project/pureainu/react-realworld-example-app/dashboard

## Dependencies Check - David

- 현재 설치된 라이브러리들과 설치된 버전 그리고 업데이트 가능한 최신 버전을 리스트 형태로 출력해준다.
- 각 라이브러리들의 관게를 트리로 출력해준다.
- 별도로 연동설정을 할 필요가 없이 아래와 같이 뱃지를 설정하면 동작
```bash
[![dependencies Status](https://david-dm.org/gloriaJun/react-realworld-example-app/status.svg)](https://david-dm.org/gloriaJun/react-realworld-example-app)
[![devDependencies Status](https://david-dm.org/gloriaJun/react-realworld-example-app/dev-status.svg)](https://david-dm.org/gloriaJun/react-realworld-example-app?type=dev)
```
