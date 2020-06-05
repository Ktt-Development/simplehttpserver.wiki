## Temporary Handler
A temporary handler limits the handler to one exchange. This can be used for single use downloads or image hosting.

The handler also accepts an optional maximum time parameter to specify the maximum time the handler can exist for.

For a random safe context you can use [`SimpleHttpServer#getRandomContext()`](https://www.kttdevelopment.com/repository/simplehttpserver/docs/com/kttdevelopment/simplehttpserver/SimpleHttpServer.html#getRandomContext()) or [`SimpleHttpServer#getRandomContext(String)`](https://www.kttdevelopment.com/repository/simplehttpserver/docs/com/kttdevelopment/simplehttpserver/SimpleHttpServer.html#getRandomContext(java.lang.String)) for a random context at a specific path.

### Example:
```java
final SimpleHttpServer server = SimpleHttpServer.create(8080);
final HttpHandler handler = new HttpHandler(){ /* ... */ };
final TemporaryHandler temp = new TemporaryHandler(handler);

server.createContext(server.getRandomContext(),temp);
```
