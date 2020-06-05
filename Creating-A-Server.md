## Creating A Simple Http/Https Server

A simple http server is created in the same way that a normal http server is created.

```java
final SimpleHttpServer server = SimpleHttpServer.create();
// https
final SimpleHttpsServer hserver = SimpleHttpsServer.create();
```

## Binding To A Port

The server must be binded to port.

```java
final SimpleHttpServer server = SimpleHttpServer.create(8080);
```
```java
final SimpleHttpServer server = SimpleHttpServer.create(new InetSocketAddress(8080));
```

If the server is not binded to a port at instantiation, it must be binded using [`#bind(int)`](https://www.kttdevelopment.com/repository/simplehttpserver/docs/com/kttdevelopment/simplehttpserver/SimpleHttpServer.html#bind(int)) or [`#bind(InetSocketAddress)`](https://www.kttdevelopment.com/repository/simplehttpserver/docs/com/kttdevelopment/simplehttpserver/SimpleHttpServer.html#bind(java.net.InetSocketAddress)).

A `BindException` will be thrown if the port is occupied, or if the server is already bound to a port.

A `IllegalArgumentException` will be thrown if the port is invalid.

## Starting The Server

The server is started by using [`#start()`](https://www.kttdevelopment.com/repository/simplehttpserver/docs/com/kttdevelopment/simplehttpserver/SimpleHttpServer.html#start()).

```java
final SimpleHttpServer server = SimpleHttpServer.create(8080);
server.start();
```

## Stopping The Server

The server can be stopped using [`#stop()`](https://www.kttdevelopment.com/repository/simplehttpserver/docs/com/kttdevelopment/simplehttpserver/SimpleHttpServer.html#stop()) or [`#stop(int)`](https://www.kttdevelopment.com/repository/simplehttpserver/docs/com/kttdevelopment/simplehttpserver/SimpleHttpServer.html#stop(int)). The parameter is the maximum amount of seconds the server can remain active before stopping; by default this value is 0 and closes the server immediately.

```java
final SimpleHttpServer server = SimpleHttpServer.create(8080);
server.start();
// ...
server.stop();
```

### Next: [[Adding Contexts]]