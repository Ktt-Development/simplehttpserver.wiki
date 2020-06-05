## Http Session
The server can track user by the ip address and port given in the exchange, however this doesn't work across multiple tabs or when the user refreshes the page; instead we use a session cookie to track a user across exchanges.

Every time an exchange happens a user is assigned an http session cookie if it doesn't already have one.
Each http session has a session id, creation time, and last accessed time.

The session of the client can be retrieved from the server using [`SimpleHttpServer#getHttpSession(HttpExchange)`](https://www.kttdevelopment.com/repository/simplehttpserver/docs/com/kttdevelopment/simplehttpserver/SimpleHttpServer.html#getHttpSession(com.sun.net.httpserver.HttpExchange)) or [`SimpleHttpServer#getHttpSession(SimpleHttpExchange)`](https://www.kttdevelopment.com/repository/simplehttpserver/docs/com/kttdevelopment/simplehttpserver/SimpleHttpServer.html#getHttpSession(com.kttdevelopment.simplehttpserver.SimpleHttpExchange)).

By default the server does not assign http sessions; to enable http sessions on the server you must assign it a http session handler using [`SimpleHttpServer#setHttpSessionHandler(HttpSessionHandler)`](https://www.kttdevelopment.com/repository/simplehttpserver/docs/com/kttdevelopment/simplehttpserver/SimpleHttpServer.html#setHttpSessionHandler(com.kttdevelopment.simplehttpserver.HttpSessionHandler)).

### Http Session Handler

The session handler accepts a cookie parameter, which determines which cookie the session id is saved in on the client. By default this value is `__session-id`.

By default session ids are given by using [`UUID#randomUUID()`](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/util/UUID.html#randomUUID()). Your own implementation can be set by overriding [`HttpSessionHandler#assignSessionId(HttpExchange)`](https://www.kttdevelopment.com/repository/simplehttpserver/docs/com/kttdevelopment/simplehttpserver/HttpSessionHandler.html#assignSessionID(com.sun.net.httpserver.HttpExchange)); make sure you handle duplicates.