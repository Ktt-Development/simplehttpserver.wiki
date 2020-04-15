### Predicate Handler

This handler accepts a `Predicate<SimpleHttpExchange>` and uses that to determine which handler to send the request to.


```java
final HttpHandler trueHandler = new HttpHandler(){ /* ... */ };
final HttpHandler falseHandler = new HttpHandler(){ /* ... */ };
final Predicate<SimpleHttpExchange> = new Predicate<>(){
    @Override
    public final boolean test(SimpleHttpExchange exchange){
        return true;
    }
}

final HttpServer server = 
```