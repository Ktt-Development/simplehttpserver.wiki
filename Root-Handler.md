### Root Handler

This handler **must** be added to the `/` context.

This handler helps resolve the issue of the root `/` context never being accessible. This also helps handle requests to contexts that don't exist. 

**Example:**

```java
final HttpHandler indexHandler  = new HttpHandler(){ /* ... */ };
final HttpHandler alt404Handler = new HttpHandler(){ /* ... */ };
final RootHandler rootHandler   = new RootHandler(indexHandler,alt404Handler);

final SimpleHttpServer server = SimpleHttpServer.create(8080);
server.create("/page");
server.create("/",rootHandler);
```

If the user were to go to `/` they would use the index handler, instead of using the `/page` handler. If the user were to go to `/missing` then the server would use the alt handler since its the most specific context. Typically a 404 page would go here.
