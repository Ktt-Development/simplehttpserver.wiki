### SSE Handler

The server sent events (SSE) handler allows a constant server to client connection stream of data. More information on what an SSE is can be found [here](https://www.w3schools.com/html/html5_serversentevents.asp).

### Pushing Events

Events can be pushed using `#send(String)` which contains only data or can be sent using `#send(String,int,String)` which contains data, the retry time, and event type. These methods are thread safe.

**Example:**
```java
final SimpleHttpServer server = SimpleHttpServer.create(8080);
final SSEHandler handler = new SSEHandler();
server.createContext("event",handler);
server.start();

while(true){
    handler.push(String.valueOf(System.currentTimeMillis()));
    Thread.sleep(1000);
}
```