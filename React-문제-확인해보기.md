```
<!-- VDOM 템플릿 구성-->
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <title>react vdom 템플릿</title> 
    <script src="https://unpkg.com/react@16/umd/react.development.js"></script>
    <script src="https://unpkg.com/react-dom@16/umd/react-dom.development.js"></script>
    <script src="https://unpkg.com/babel-standalone@6.15.0/babel.min.js"></script>
</head>
<body>
    <!-- 리액트 컴포넌트가 그려진 대상(부모)-->
    <div id='root'></div>
    <script type='text/babel'>
    
    // 화면에 h2태그로 title이 나오고
    // <ul> <li>한국</li><li>미국</li>....</ul>

    class Mylist extends React.Component
    {
        render () {
            
            const tmpStr = this.props.items.split(',')
            let tmpCon = []
            for (let index = 0; index < 4; index++) {
                tmpCon[index] = tmpStr[index] ;
            }
            console.log(tmpCon)
            return (
                <div>
                    <h2>{this.props.title}</h2>
                    <ul>
                        <li>{tmpCon[0]}</li>
                        <li>{tmpCon[1]}</li>
                        <li>{tmpCon[2]}</li>
                        <li>{tmpCon[3]}</li>
                    </ul> 
                </div>
            )
        }
    }

    var html = <div>
                <Mylist title='국가리스트' items='한국,미국,일본,중국' />
               </div>
               
    var root = document.querySelector('#root')
    ReactDOM.render(html, root)
    </script>
</body>
</html>
```