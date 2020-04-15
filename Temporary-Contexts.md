### Adding A Temporary Context
The SimpleHttpServer library offers a method to add temporary context. These are contexts that will delete themselves after the first connection. This can be used for single use download links or file hosting. 

Temporary contexts are created by using `#createTemporaryContext`. This method has three parameters, context, handler, and max time; each one of these is optional.

#### Context
The context determines at which path the handler will be put at. If no parameter is passed for this value then the server will generate a unique link.

#### Handler
This is the handler for the context.

#### Max Time
This is the maximum time that the context will exist for in milliseconds. The temporary context will be removed after the first connection, or after it reaches this time, whichever comes first. By default the context will not delete itself until the first connection.

### For Developers:
The `#createTemporaryContext` method returns the `HttpContext` of the temporary handler, which wraps any handlers passed as a parameter. This also means that the server is actually hosting the temporary handler and not the handler passed by the parameter.