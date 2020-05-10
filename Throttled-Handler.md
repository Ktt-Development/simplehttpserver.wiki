## Throttled Handler

The throttled handler limits the amount of simultaneous connections to a handler.

The handler requires a connection throttler, which determines how to allocate the connections.

### Server Throttler

The server throttler limits the amount of exchanges that can use a handler simultaneously. 

It accepts an optional predicate for the exchange which determines which exchanges are subject to the limit. This is where you would put exempt connections.

### Session Throttler

The session throttler limits the amount of simultaneous exchanges that a single user can use.

It accepts an optional predicate for the session that determines which sessions are subject to the limit. This is where you would put exempt users.

See [Http Session](Http-Session) for more details.

### More: [[Multithreaded Server]]