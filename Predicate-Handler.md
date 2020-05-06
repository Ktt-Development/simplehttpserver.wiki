## Predicate Handler

This handler accepts a `Predicate<HttpExchange>` and uses that to determine which handler to send the request to.

### Example:

```java
final HttpHandler trueHandler = new HttpHandler(){ /* ... */ };
final HttpHandler falseHandler = new HttpHandler(){ /* ... */ };
final Predicate<HttpExchange> predicate = new Predicate<>(){
    @Override
    public final boolean test(HttpExchange exchange){
        return true;
    }
}

final SimpleHttpServer server = SimpleHttpServer.create(8080);
server.createContext("/",new PredicateHandler(trueHandler,falseHandler,predicate));
```