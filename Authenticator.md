### Simple Http Exchange Authenticator

The authenticator runs before any simple http handlers process the exchanges, the `#authenticate(SimpleHttpExchange)` must returns a `boolean` of whether the exchange should proceed to the handler the authenticator is added to.