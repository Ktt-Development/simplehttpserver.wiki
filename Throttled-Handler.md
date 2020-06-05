## Throttled Handler

The throttled handler limits the amount of simultaneous connections to a handler.

The handler requires a connection throttler, which determines how to allocate the connections.

### Exchange Throttler

The exchange throttler limits the amount of simultaneous connections a single ip can have. 

The maximum amount of connections is determined by overriding [`#getMaxConnections(HttpExchange)`](https://www.kttdevelopment.com/repository/simplehttpserver/docs/com/kttdevelopment/simplehttpserver/handler/ExchangeThrottler.html#getMaxConnections(com.sun.net.httpserver.HttpExchange)).

### Server Exchange Throttler

The server exchange throttler limits the amount of simultaneous connections a single ip can have and the total connections the server can have.

The maximum amount of individual connections is determined by overriding [`#getMaxConnections(HttpExchange)`](https://www.kttdevelopment.com/repository/simplehttpserver/docs/com/kttdevelopment/simplehttpserver/handler/ServerExchangeThrottler.html#getMaxConnections(com.sun.net.httpserver.HttpExchange)). 

The maximum amount of total connections is determined by using [`#setMaxServerConnections(int)`](https://www.kttdevelopment.com/repository/simplehttpserver/docs/com/kttdevelopment/simplehttpserver/handler/ServerExchangeThrottler.html#setMaxServerConnections(int)).

An exchange can be exempt from the server limit if it returns true from [`#canIgnoreConnectionLimit(HttpExchange)`](https://www.kttdevelopment.com/repository/simplehttpserver/docs/com/kttdevelopment/simplehttpserver/handler/ServerExchangeThrottler.html#canIgnoreConnectionLimit(com.sun.net.httpserver.HttpExchange)) (can be overriden).

## 

See [Http Session](Http-Session) for more details.

## Multithreaded server is not processing requests in parallel.

Requests on the same context will process in parallel only for the user. This issue is caused by the browser, where it will not send duplicate requests to the same context to the server at the same time. 

This is better explained [here](https://stackoverflow.com/a/58676470).

This issue can be resolved by using Internet Explorer or Microsoft Edge.

### More: [[Multithreaded Server]]