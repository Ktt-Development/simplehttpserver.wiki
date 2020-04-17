### Getting Cookies
To get cookies you use the `#getCookies()` method in a [simple http exchange](Simple-Http-Exchange). This returns a hash map with keys and values for the cookies that the client has loaded for that server.

### Setting Cookies
Cookies can be set by using `#setCookie(SimpleHttpCookie)` in the [exchange](Simple-Http-Exchange). Cookies can be removed by setting a blank value.

### Simple Http Cookie
The cookie constructor requires a name, value, secure and httpOnly fields. More information on the parameters can be found [here](https://developer.mozilla.org/en-US/docs/Web/HTTP/Cookies).

### Next: [HttpSession](Http-Session)