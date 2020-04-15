### Adding Contexts

Contexts (more commonly known as *pages*) can be added using `#createContext(String)` and `#createContext(String,HttpHandler)`, where the first parameter is the context on the server and the [handler](handler) is the content.

```java
final SimpleHttpServer server = SimpleHttpServer.create(8080);

server.createContext("/some/web/page");

server.createContext(
    "/some/other/web/page",
    new HttpHandler(){
        @Override
        public final void handle(final HttpExchange exchange) throws IOException {
            // ...
        }  
    }
);
```

### Next: [Using Handlers](Simple-Http-Handler)
### Next: [Accessing The Server](Accessing-The-Server)