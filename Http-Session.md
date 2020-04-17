## Http Session
The server can track user by the ip address and port given in the exchange, however this doesn't work across multiple tabs or when the user refreshes the page; instead we use a session cookie to track a user across exchanges.

Every time an exchange happens a user is assigned an http session cookie if it doesn't already have one.
Each http session has a session id, creation time, and last accessed time (which can be refreshed using `#updateLastAccessTime()`). 

The session of the client can be retrieved from a [simple http exchange](Simple-Http-Exchange) using the `#getHttpSession()` method.

## For Developers: Cookies
The Http Session uses the `__session-id` cookie. Setting this cookie value yourself will cause issues for the server.