## Simple Http Exchange

The exchange sends information about the request, like the server it came from and the native [exchange](https://docs.oracle.com/javase/8/docs/jre/api/net/httpserver/spec/com/sun/net/httpserver/HttpExchange.html). The exchange also includes information about the user, like the ip address and URL that was used with that request.

## GET Request

If the user sends a `GET` request the server will return a map of the keys and values for the request. This can be retrieved using the [`#getGetMap()`](https://www.kttdevelopment.com/repository/simplehttpserver/docs/com/kttdevelopment/simplehttpserver/SimpleHttpExchange.html#getGetMap()) method in the exchange.

## POST Request

If the user sends a `POST` request the server will also return a map of keys and values for the request.

### multipart/form-data

This library adds support for multipart forms in a map containing the headers, content type, and values for each key.

#### Example:
```json
{
    "name_of_key" : {
        "headers": { },
        "value": ""
    },
    "name_of_file_key": {
        "headers": {
            "Content-Disposition": {
                "header-name": "Content-Disposition",
                "header-value": "form-data",
                "parameters": {
                    "filename": "file.txt",
                    "name": "file"
                }
            },
            "Content-Type": {
                "header-name": "Content-Type",
                "header-value": "text/plain",
                "parameters": {}
            }
        },
        "value": "value in bytes"
    }
}
```
Note that files sent through an exchange will be sent as bytes and not a file.

## Response

To send response headers you would set the headers in the [`#getResponseHeaders()`](https://www.kttdevelopment.com/repository/simplehttpserver/docs/com/kttdevelopment/simplehttpserver/SimpleHttpExchange.html#getResponseHeaders()) method and send using the [`#sendReponseHeaders(int,long)`](https://www.kttdevelopment.com/repository/simplehttpserver/docs/com/kttdevelopment/simplehttpserver/SimpleHttpExchange.html#sendResponseHeaders(int,long)) or any of the other `#send(...)` methods provided by the library.

The headers are sent with a response code. More information on those can be found [here](https://www.iana.org/assignments/http-status-codes/http-status-codes.xhtml).

**If a request does not send headers then the server will retry the handler.**

## Sending Data

Data can be sent to the user using the `#send(...)` method. To send data you would write to the `OutputStream` provided to the exchange, this library simplifies this so you only have to pass a `String` or `byte` array to the `#send(...)` method. 

The gzip parameter allows you to zip the response to the client to send more efficiently.

When you are done you must use the [`#close()`](https://www.kttdevelopment.com/repository/simplehttpserver/docs/com/kttdevelopment/simplehttpserver/SimpleHttpExchange.html#sendResponseHeaders(int,long)) method to avoid a potential memory leak.

#### Next: [Cookies](cookies)
#### Next: [Http-Session](session)