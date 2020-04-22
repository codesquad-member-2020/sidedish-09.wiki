### 상대경로 임포트시 문제점
```
import util from '../../../utils/common.js'
```
패키지 구조가 깊어질수록 임포트하기 번거로워 진다

```
import util from 'utils/common.js'
```
와 같이 간단하게 임포트 하는 방법?

### 절대 경로로 임포트 하기
> 절대경로를 바꾸거나 추가하는 방법
 - Babel plugin
 - Webpack, Fusebox, … ( module bundlers )
 - create-react-app, create-react-app-ts

#### Babel plugin
```
"plugins": [
  [
    "module-resolver",
    {
      "alias": {
        "~/*": "./src"
      }
    }
  ], 
  ...
]
```
 - .babelrc에 module-resolver 설정만 해주면 끝. 
 - src폴더 기준 ‘~/utils/my-utils’가 가능하다. 
 - babel을 이용하는 프로젝트라면 리액트가 아니더라도 사용가능하며 가장 간단한 해결방안인듯 싶다.

#### Webpack, Fusebox
##### Webpack - webpack.config.js 설정
```
resolve: {
  modules: [
    path.join(__dirname, "src"),
    "node_modules"
  ]
}
```

##### Fusebox - fuse.js에 homeDir 설정
```
FuseBox.init({
  homeDir: "src",
  ...
});
```
처럼 homeDir만 지정해주면 homeDirectory기준 ‘~/utils/my-utils’가 가능하다.

#### create-react-app, create-react-app-ts
.env파일에 NODE_PATH=src/ 설정만 하면 끝.

#### VSCode path 설정
 - VSCode 툴에서도 설정한 path를 인식해야 파일 추적이 정상 동작할 것이다.
자바스크립트일 경우 jsconfig.json
타입스크립트일 경우 tsconfig.json
파일 생성 후 아래와 같이 설정해주면 된다.
```
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "*": [
        "*",
        "src/*"
      ]
    }
  }
}
```

#### Pitfall
 - babel플러그인, fusebox 경우, 임포트 시 “~”나 다른 특수문자?로 path를 명시해줘야 동작한다.

### 여러 방법중에 huey는 jsconifg 방식을 사용하고있습니다~

