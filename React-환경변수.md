#### 커스텀 환경변수 설정

##### .env파일을 이용한 환경변수 설정

> 각 환경 별로 변수를 다르게 설정하고 싶으면 프로젝트 루트디렉토리에서 .env 파일을 사용하면 된다
 - .env: 기본 파일.
 - .env.local: .env를 덮어쓰는 파일. Test를 제외한 모든 환경에서 로딩된다.
 - .env.development, .env.test, .env.production: 각 환경 별 파일.
 - .env.development.local, .env.test.local, .env.production.local: 각각 env.* 를 덮어쓰는 파일.

> 각 npm 스크립트에 대해 각 파일들은 다음과 같은 우선 순위를 갖는다.
 - npm start: .env.development.local > .env.develpment > .env.local > .env
 - npm run build: .env.production.local > .env.production > .env.local > .env
 - npm test: .env.test.local > .env.test > .env (위에 서술한 것처럼 .env.local은 로딩 대상이 아니다.)

##### 커스텀 환경변수 예제

.env.development
```
 REACT_APP_BACKEND_HOST=https://h3rb9c0ugl.execute-api.ap-northeast-2.amazonaws.com/develop/baminchan/main
```

component
```
import React from 'react';

function App() {
  return (
    <div className="App">
      {process.env.REACT_APP_BACKEND_HOST}
    </div>
  );
}

export default App;
```

-  환경변수를 사용하는 쪽에서는 ‘process.env.환경변수명’ 으로 값을 호출

> 커스텀 환경변수를 사용할 때 주의할 점은 환경변수의 이름이 반드시 ‘REACT_APP_’으로 시작해야 한다는 점이다. ‘REACT_APP_’으로 시작하지 않은 환경변수는 무시한다.