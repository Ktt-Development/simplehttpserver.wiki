## Http Handler

A http handler is what handles a request when the user enters a context. This is passed with a [`HttpExchange`](https://docs.oracle.com/en/java/javase/11/docs/api/jdk.httpserver/com/sun/net/httpserver/HttpExchange.html) which contains information about that request.

```java
final HttpServer server = HttpServer.create(8080):
server.createContext(
    "/",
    new HttpHandler(){
        @Override
        public final void handle(final HttpExchange httpExchange){
            // handle the request here
        }
    }
);

// lambda
server.createContext("/lambda",(httpExchange) -> { /* handle the request here */ });
```

The information that the user receives is the information that is written to the `OutputStream` along with any response headers.

## A SIMPLE Http Handler

This library simplifies this with a [`SimpleHttpHandler`](https://www.kttdevelopment.com/repository/simplehttpserver/docs/com/kttdevelopment/simplehttpserver/SimpleHttpHandler.html); this is similar to the native handler but it uses a [simplified http exchange](Simple-Http-Exchange).

```java
final HttpServer server = HttpServer.create(8080):
server.createContext(
    "/",
    new SimpleHttpHandler(){
        @Override
        public final void handle(final SimpleHttpExchange exchange){
            // handle the request here
        }
    }
);
```

The information that the user receives is the information passed to the simplified `#send` method and the response headers. More information on this can be found [here](Simple-Http-Exchange).

## Handler Runs More Than Once

If an exchange does not receive response headers then the handler will retry multiple times.

## No Response & No Exceptions

Any exceptions thrown in handlers are not sent to the server, they are consumed by the handler. Stack trace information can only be retrieved using a try catch.
```java
final HttpHandler handler = new HttpHandler(){
    @Override
    public final void handle(final HttpExchange httpExchange){
        try{
            // ...
        }catch(final Exception e){
            e.printStackTrace();
        }
    }
}
```

### Next: [Simple Http Exchange](Simple-Http-Exchange)