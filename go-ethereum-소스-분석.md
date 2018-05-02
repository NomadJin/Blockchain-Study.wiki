## 1. 소스 받기 및 코드 분석

## geth란?
geth는 golang 으로 구현한 이더리움 클라이언트 중 하나이며, geth는 이더리움 프로토콜의 공식 구현체로 충실하게 스펙을 구현하고 있음.

### 소스 받기

```
$ git clone https://github.com/ethereum/go-ethereum.git
```

만약 golang 개발 환경이 구축되어 있다면

```
$ go get -d github.com/ethereum/go-ethereum
```

### Frontier로 전환

```
$ git checkout v1.0.0
```

### 도구 셋팅

VS code를 사용

golang 코드를 실행해 보고 싶다면 아래 url 로
- [https://play.golang.org/p/70Txg8kmIKi](https://play.golang.org/p/70Txg8kmIKi)

### main 함수 분석

main.go
```
func main() {
	runtime.GOMAXPROCS(runtime.NumCPU())
	defer logger.Flush()
	if err := _**app.Run(os.Args)**_; err != nil {
		fmt.Fprintln(os.Stderr, err)
		os.Exit(1)
	}
}
```

main 함수의 역할은 app.Run() 호출하는 것이 핵심
- app 인스턴스는 어디에 선언되어 있는 것?
- app 인스턴스의 초기화 로직은 어디에?


app 인스턴스의 선언부
```
var (
	gitCommit       string // set via linker flag
	nodeNameVersion string
	app             *cli.App
)
```


