## Getting Cookies
To get cookies you use the [`SimpleHttpExchange#getCookies()`](https://www.kttdevelopment.com/repository/simplehttpserver/docs/com/kttdevelopment/simplehttpserver/SimpleHttpExchange.html#getCookies()) method in a [[simple http exchange]]. This returns a hash map with keys and values for the cookies that the client has loaded for that server.

## ~~Cooking~~ Creating Cookies
To create a cookie use the [`SimpleHttpCookie.Builder`](https://www.kttdevelopment.com/repository/simplehttpserver/docs/com/kttdevelopment/simplehttpserver/SimpleHttpCookie.Builder.html), this requires a name and value for the cookie. Information on the additional fields can be found [here](https://developer.mozilla.org/en-US/docs/Web/HTTP/Cookies).

## Setting Cookies
Cookies can be set by using [`#setCookie(SimpleHttpCookie)`](https://www.kttdevelopment.com/repository/simplehttpserver/docs/com/kttdevelopment/simplehttpserver/SimpleHttpExchange.html#setCookie(com.kttdevelopment.simplehttpserver.SimpleHttpCookie)) in the [exchange](Simple-Http-Exchange). Cookies can be removed by setting a blank value. 

Cookies can also be set using the simplified method [`#setCookie(String, String)`](https://www.kttdevelopment.com/repository/simplehttpserver/docs/com/kttdevelopment/simplehttpserver/SimpleHttpExchange.html#setCookie(java.lang.String,java.lang.String)), setting only the key and value.