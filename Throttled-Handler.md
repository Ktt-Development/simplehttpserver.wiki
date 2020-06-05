## Throttled Handler

The throttled handler limits the amount of simultaneous connections to a handler.

The handler requires a connection throttler, which determines how to allocate the connections.

**By default the server runs requests in series; you must use a [[multithreaded server]] for the throttler to work properly.**

### Exchange Throttler

The exchange throttler limits the amount of simultaneous connections a single ip can have. 

The maximum amount of connections is determined by overriding [`#getMaxConnections(HttpExchange)`](https://www.kttdevelopment.com/repository/simplehttpserver/docs/com/kttdevelopment/simplehttpserver/handler/ExchangeThrottler.html#getMaxConnections(com.sun.net.httpserver.HttpExchange)).

### Server Exchange Throttler

The server exchange throttler limits the amount of simultaneous connections a single ip can have and the total connections the server can have.

The maximum amount of individual connections is determined by overriding [`#getMaxConnections(HttpExchange)`](https://www.kttdevelopment.com/repository/simplehttpserver/docs/com/kttdevelopment/simplehttpserver/handler/ServerExchangeThrottler.html#getMaxConnections(com.sun.net.httpserver.HttpExchange)). 

The maximum amount of total connections is determined by using [`#setMaxServerConnections(int)`](https://www.kttdevelopment.com/repository/simplehttpserver/docs/com/kttdevelopment/simplehttpserver/handler/ServerExchangeThrottler.html#setMaxServerConnections(int)).

An exchange can be exempt from the server limit if it returns true from [`#canIgnoreConnectionLimit(HttpExchange)`](https://www.kttdevelopment.com/repository/simplehttpserver/docs/com/kttdevelopment/simplehttpserver/handler/ServerExchangeThrottler.html#canIgnoreConnectionLimit(com.sun.net.httpserver.HttpExchange)) (can be overridden).

### Session Throttler

The exchange throttler limits the amount of simultaneous connections a single session can have.

An [Http Session Handler](https://www.kttdevelopment.com/repository/simplehttpserver/docs/com/kttdevelopment/simplehttpserver/HttpSessionHandler.html) is required in order for the handler to retrieve sessions from the server.

See [[Http Session]] for more details.

The maximum amount of session connections is determined by overriding [`#getMaxConnections(HttpSession, HttpExchange)`](https://www.kttdevelopment.com/repository/simplehttpserver/docs/com/kttdevelopment/simplehttpserver/handler/SessionThrottler.html#getMaxConnections(com.kttdevelopment.simplehttpserver.HttpSession,com.sun.net.httpserver.HttpExchange)).

### Server Session Throttler

The server session throttler limits the amount of simultaneous connections a single session can have and the total connections the server can have.

An [Http Session Handler](https://www.kttdevelopment.com/repository/simplehttpserver/docs/com/kttdevelopment/simplehttpserver/HttpSessionHandler.html) is required in order for the handler to retrieve sessions from the server.

See [[Http Session]] for more details.

The maximum amount of individual connections is determined by overriding [`#getMaxConnections(HttpSession, Http Exchange)`](https://www.kttdevelopment.com/repository/simplehttpserver/docs/com/kttdevelopment/simplehttpserver/handler/ServerSessionThrottler.html#getMaxConnections(com.kttdevelopment.simplehttpserver.HttpSession,com.sun.net.httpserver.HttpExchange)).

The maximum amount of total connections is determined by using [`#setMaxServerConnection(int)`](https://www.kttdevelopment.com/repository/simplehttpserver/docs/com/kttdevelopment/simplehttpserver/handler/ServerSessionThrottler.html#setMaxServerConnections(int)).

An exchange can be exempt from the server limit if it returns true from [`#canIgnoreConnectionLimit(HttpSession, HttpExchange)`](https://www.kttdevelopment.com/repository/simplehttpserver/docs/com/kttdevelopment/simplehttpserver/handler/ServerSessionThrottler.html#canIgnoreConnectionLimit(com.kttdevelopment.simplehttpserver.HttpSession,com.sun.net.httpserver.HttpExchange)) (can be overridden).

## Multithreaded server is not processing requests in parallel.

Requests to the same context will not run in parallel for a user that is accessing the same page more than once. This issue is caused by the browser, where it will not send duplicate requests to the same context to the server at the same time. 

This is better explained [here](https://stackoverflow.com/a/58676470).

This issue can be resolved by using Internet Explorer or Microsoft Edge.

### More: [[Multithreaded Server]]