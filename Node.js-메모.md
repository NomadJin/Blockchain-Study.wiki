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


## 168 express 모듈 - connect-multipart 메들웨어

```
{ comment: 'tetsts', submit: 'upload' } { image: 
   { fieldName: 'image',
     originalFilename: 'IP.jpg',
     path: 'c:\\projects\\node_example_200\\nodejs_practice_01\\upload\\S3zqWsdQvSZhhc0q583k_0hq.jpg',
     headers: 
      { 'content-disposition': 'form-data; name="image"; filename="IP.jpg"',
        'content-type': 'image/jpeg' },
     size: 258720,
     name: 'IP.jpg',
     type: 'image/jpeg' } }
TypeError: new_path must be a string or Buffer
    at Object.fs.rename (fs.js:778:11)
    at app.post (c:\projects\node_example_200\nodejs_practice_01\169_express 모듈10.js:20:8)
    at Layer.handle [as handle_request] (c:\projects\node_example_200\nodejs_practice_01\node_modules\express\lib\router\layer.js:95:5)
    at next (c:\projects\node_example_200\nodejs_practice_01\node_modules\express\lib\router\route.js:137:13)
    at Route.dispatch (c:\projects\node_example_200\nodejs_practice_01\node_modules\express\lib\router\route.js:112:3)
    at Layer.handle [as handle_request] (c:\projects\node_example_200\nodejs_practice_01\node_modules\express\lib\router\layer.js:95:5)
    at c:\projects\node_example_200\nodejs_practice_01\node_modules\express\lib\router\index.js:281:22
    at Function.process_params (c:\projects\node_example_200\nodejs_practice_01\node_modules\express\lib\router\index.js:335:12)
    at next (c:\projects\node_example_200\nodejs_practice_01\node_modules\express\lib\router\index.js:275:10)
    at Form.<anonymous> (c:\projects\node_example_200\nodejs_practice_01\node_modules\connect-multiparty\index.js:109:9)
```


## MySQL 연동 문제

```
[Running] node "c:\projects\node_example_200\nodejs_practice_01\178_MySQL_3.js"
c:\projects\node_example_200\nodejs_practice_01\178_MySQL_3.js:21
    if (error) throw error;
               ^

Error: ER_NOT_SUPPORTED_AUTH_MODE: Client does not support authentication protocol requested by server; consider upgrading MySQL client
    at Handshake.Sequence._packetToError (c:\projects\node_example_200\nodejs_practice_01\node_modules\mysql\lib\protocol\sequences\Sequence.js:52:14)
    at Handshake.ErrorPacket (c:\projects\node_example_200\nodejs_practice_01\node_modules\mysql\lib\protocol\sequences\Handshake.js:130:18)
    at Protocol._parsePacket (c:\projects\node_example_200\nodejs_practice_01\node_modules\mysql\lib\protocol\Protocol.js:279:23)
    at Parser.write (c:\projects\node_example_200\nodejs_practice_01\node_modules\mysql\lib\protocol\Parser.js:76:12)
    at Protocol.write (c:\projects\node_example_200\nodejs_practice_01\node_modules\mysql\lib\protocol\Protocol.js:39:16)
    at Socket.<anonymous> (c:\projects\node_example_200\nodejs_practice_01\node_modules\mysql\lib\Connection.js:103:28)
    at Socket.emit (events.js:180:13)
    at addChunk (_stream_readable.js:269:12)
    at readableAddChunk (_stream_readable.js:256:11)
    at Socket.Readable.push (_stream_readable.js:213:10)
    --------------------
    at Protocol._enqueue (c:\projects\node_example_200\nodejs_practice_01\node_modules\mysql\lib\protocol\Protocol.js:145:48)
    at Protocol.handshake (c:\projects\node_example_200\nodejs_practice_01\node_modules\mysql\lib\protocol\Protocol.js:52:23)
    at Connection.connect (c:\projects\node_example_200\nodejs_practice_01\node_modules\mysql\lib\Connection.js:130:18)
    at Object.<anonymous> (c:\projects\node_example_200\nodejs_practice_01\178_MySQL_3.js:12:12)
    at Module._compile (module.js:649:30)
    at Object.Module._extensions..js (module.js:660:10)
    at Module.load (module.js:561:32)
    at tryModuleLoad (module.js:501:12)
    at Function.Module._load (module.js:493:3)
    at Function.Module.runMain (module.js:690:10)
```

## 183 socket.io 클라이언트

실시간 채팅 기능을 구현하기 위해서는 웹 소켓(Web Socket)을 사용해야 한다. 웹 소켓은 HTML5에서 사용하는 표준기술로 웹 소켓을 연결한 후 양방향으로 데이터를 주고받을 수 있다. 하지만 HTTP 프로토콜을 사용해서 연결하ㅣ 때문에 이 기술을 지원하지 않는 낮은 버전의 웹 브라우저에서는 사용할 수 없다. 하지만 Node.js에서는 socket.io 모듈을 사용하여 낮은 버전 브라우저에도 사용할 수 있다.


### 라우팅

라우팅은 애플리케이션 엔드 포인트의 정의, 그리고 URI가 클라이언트 요청에 응답하는 방식을 말한다.

