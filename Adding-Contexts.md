### Adding Contexts

Contexts (more commonly known as *pages*) can be added using `#createContext(String)` and `#createContext(String,HttpHandler)`, where the first parameter is the context on the server and the [handler](Simple-Http-Handler) is the content.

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

Contexts in a Http Server are case sensitive and will use the most specific context available.

**Example:** If a user goes to `/this/web/page` and there are only handlers for `/this` and `/this/web`, then the context `/this/web` would be used because it is the most specific one that exists on the server.

Consequently this means by adding any amount of contexts, the root `/` context (typically the `index` or homepage) would never be accessed because it is always the least specific. This can be resolved by using a [root handler](root-handler).

### Next: [Using Handlers](Simple-Http-Handler)
### Next: [Accessing The Server](Accessing-The-Server)