## Simple Http Exchange

The exchange sends information about the request, like the server it came from and the native [exchange](https://docs.oracle.com/javase/8/docs/jre/api/net/httpserver/spec/com/sun/net/httpserver/HttpExchange.html). The exchange also includes information about the user, like the ip address and URL that was used with that request.

## GET Request

If the user sends a `GET` request the server will return a map of the keys and values for the request. This can be retrieved using the `#getGetMap()` method in the exchange.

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

#### Next: [Cookies](cookies)
#### Next: [Http Session](session)