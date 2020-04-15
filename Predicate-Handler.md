### Predicate Handler

This handler accepts a `Predicate<SimpleHttpExchange>` and uses that to determine which handler to send the request to.


```java
final HttpHandler trueHandler = new HttpHandler(){ /* ... */ };
final HttpHandler falseHandler = new HttpHandler(){ /* ... */ };
final Predicate<SimpleHttpExchange> predicate = new Predicate<>(){
    @Override
    public final boolean test(SimpleHttpExchange exchange){
        return true;
    }
}

final SimpleHttpServer server = SimpleHttpServer.create(8080);
server.createContext("/",new PredicateHandler(trueHandler,falseHandler,predicate));
```