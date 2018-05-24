## 159 winston 모듈(로그 파일)

winston 모듈은 로그를 남기거나 보관할 때 활용된다.

아래 오류 확인 필요

```
fs.js:909
  return binding.mkdir(pathModule.toNamespacedPath(path),
                 ^

Error: ENOENT: no such file or directory, mkdir 'c:\projects\node_example_200\nodejs_practice_01\Log\logs._yyyy-05-We.5\23'
    at Object.fs.mkdirSync (fs.js:909:18)
    at c:\projects\node_example_200\nodejs_practice_01\node_modules\file-stream-rotator\FileStreamRotator.js:480:20
    at Array.reduce (<anonymous>)
    at mkDirForFile (c:\projects\node_example_200\nodejs_practice_01\node_modules\file-stream-rotator\FileStreamRotator.js:468:27)
    at Object.FileStreamRotator.getStream (c:\projects\node_example_200\nodejs_practice_01\node_modules\file-stream-rotator\FileStreamRotator.js:394:5)
    at new DailyRotateFile (c:\projects\node_example_200\nodejs_practice_01\node_modules\winston-daily-rotate-file\daily-rotate-file.js:81:57)
    at Object.<anonymous> (c:\projects\node_example_200\nodejs_practice_01\159_winton 모듈.js:18:9)
    at Module._compile (module.js:649:30)
    at Object.Module._extensions..js (module.js:660:10)
    at Module.load (module.js:561:32)
```

## 166 express 모듈 - routher 미들웨어
페이지 라우팅을 모듈로 분리하는 라우터 모듈화 기능 : [http://expressjs.com/ko/guide/routing.html](http://expressjs.com/ko/guide/routing.html)

## 168 express 모듈 - cookie-parser 메들웨어

쿠키란 인터넷 사용자가 어떠한 웹사이트를 방문 할 경우 그 사이트가 사용하고 있는 서버를 통해 인터넷 사용자의 컴퓨터에 저장되는 작은 기록 정보 파일이다.