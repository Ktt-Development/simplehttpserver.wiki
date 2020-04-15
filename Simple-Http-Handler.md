### Http Handler
A http handler is what handles a request when the user enters a context. This is passed with a `HttpExchange` which contains information about that request.

```java
final HttpServer server = HttpServer.create(8080):
server.createContext(
    "/",
    new HttpHandler(){
        @Override
        public final void handle(final HttpExchange exchange){
            // ...
        }
    }
```