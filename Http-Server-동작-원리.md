## 출처 : http://www.nextree.co.kr/p8574/
* Http Server 는 리스너 기반으로 동작한다. 
* Http Server는 서버 인스턴스 생성시 리스너가 등록되어야 요청 처리를 할 수 있는 것. 
* 이러한 리스너는 함수 형태로 존재한다. 우리는 요청을 처리 할 수 있는 함수를 정의해야 한다.<br>
기명함수 방식
<pre>
var http = require('http');

function onRequest(request, response) {  
    response.writeHead(200, {'Content-Type' : 'text/plain'});
    response.write('Hello World');
    response.end();
}
http.createServer(onRequest).listen(8888);                     // 서버 인스턴스 생성시에 함수를 전달 -> 리스너를 등록해줌
</pre>
익명함수 방식
<pre>
var http = require('http');

http.createServer(function (request, response) {  
    response.writeHead(200, {'Content-Type' : 'text/plain'});
    response.write('Hello nodejs');
    response.end();
}).listen(8888);
</pre>
add.listener() 활용방식
<pre>
// 요청 이벤트인 'request' 와 클라이언트 접속 이벤트인 'connection' 를 따로 처리할 수 있다.
var http = require('http');

var server = http.createServer();

server.addListener('request', function (request, response) {  
    console.log('requested...');
    response.writeHead(200, {'Content-Type' : 'text/plain'});
    response.write('Hello nodejs');
    response.end();
});

server.addListener('connection', function(socket){  
    console.log('connected...');
});

server.listen(8888);
</pre>