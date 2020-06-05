## Adding Contexts

Contexts (more commonly known as *pages*) can be added using [`#createContext(String)`](https://www.kttdevelopment.com/repository/simplehttpserver/docs/com/kttdevelopment/simplehttpserver/SimpleHttpServer.html#createContext(java.lang.String)) and [`#createContext(String, HttpHandler)`](https://www.kttdevelopment.com/repository/simplehttpserver/docs/com/kttdevelopment/simplehttpserver/SimpleHttpServer.html#createContext(java.lang.String,com.sun.net.httpserver.HttpHandler)), where the first parameter is the context on the server and the [handler](Simple-Http-Handler) is the content.

```java
final SimpleHttpServer server = SimpleHttpServer.create(8080);

server.createContext("/some/web/page");

server.createContext(
    "/some/other/web/page",
    new HttpHandler(){
        @Override
        public final void handle(final HttpExchange httpExchange){
            // ...
        }  
    }
);
```

Contexts in a Http Server are case sensitive and will use the most specific context available.

**Example:** If a user goes to `/this/web/page` and there are only handlers for `/this` and `/this/web`, then the context `/this/web` would be used because it is the most specific one that exists on the server.

This consequently means that any handler added to the root `/` context would handle all requests that don't have a handler, since its the most specific one available. To resolve this issue you can use a [root handler](root-handler).

### Next: [Using Handlers](Simple-Http-Handler)
### Next: [Accessing The Server](Accessing-The-Server)