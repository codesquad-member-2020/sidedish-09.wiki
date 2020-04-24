### react alias
 - react에서 절대경로로 수정은 이전 방식과 많이 달랐다
 - jsconfig 방식은 override를 해서 사용해야 했고
 - .env에서 node path를 수정하는방식은 작동하지 않았다
 
 - 그래서 eject를 하면 해결 가능하나,
 한번 eject를 하면 React의 버전업에 대한 자동으로 다른 구성요소 및 설정이 변경되는 장점을 잃어버리게 되어 다른방식을 찾아보았다

### react-app-rewired, craco

 - 두가지 방식이 있었지만 craco를 적용해 보았다

> 1. 설치
```
$ yarn add @craco/craco
$ yarn add --dev craco-alias
```

> 2. package.json 파일을 수정한다. (react-script를 craco로 변경)
```
{
    ...
     "scripts": {
	"start": "craco start",
	"build": "craco build",
	"test": "craco test",
	"eject": "react-scripts eject"
     },
     ...
}
```

> 3. jsconfig.paths.json 파일을 루트에 생성하고 paths 설정을 한다.
```
{
    "compilerOptions": {
	"baseUrl": "src",
	"paths": {
	    "~/*": ["./*"],
	}
    }
}
```

> 4. jsconfig.json 맨 윗 라인에 확장 옵션을 넣는다.
```
{
	"extends": "./jsconfig.paths.json",
        "compilerOptions": {
         },
}
```


> 5. craco.config.js 파일을 루트에 생성 후 webpack 설정을 변경하면 된다.
```
const CracoAlias = require('craco-alias');

module.exports = {
    plugins: [
	{
	    plugin: CracoAlias,
	    options: {
	        source: 'jsconfig',
	        jsConfigPath: 'jsconfig.paths.json',
	    },
	},
    ],
};
```

> 6. 사용
```
 import {testStyle} from '../../../style/testStyle' 방식이 아니라
 import {testStyle} from 'style/testStyle' src기준으로 바로 접근이 가능하다
```