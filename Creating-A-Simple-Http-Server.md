### Creating A Simple Http Server

A simple http server is created in the same way that a normal http server is created.
```java
final SimpleHttpServer server = SimpleHttpServer.create();
```

### Binding To A Port

The server can be binded to a port using an `int` of the port value, or using an `InetSocketAddress`
```java
final SimpleHttpServer server = SimpleHttpServer.create(8080);
```
```java
final SimpleHttpServer server = SimpleHttpServer.create(new InetSocketAddress(8080));
```
If the server is not binded to a port at instantiation, it must be binded using `#bind(int)` or `#bind(InetSocketAddress)`.


```java
final SimpleHttpServer server = SimpleHttpServer.create();
server.bind(new InetSocketAddress(8080));
```
A `BindException` will be thrown if the port is occupied, or if the server is already bound to a port.

A `IllegalArgumentException` will be thrown if the port is invalid.

### Starting The Server

The server is started by using `#start()`.
```java
final SimpleHttpServer server = SimpleHttpServer.create(8080);
server.start();
```

### Stopping The Server

The server can be stopped using `#stop()` or `#stop(int)`. The int parameter is the maximum amount of seconds the server can remain active before stopping, by default this value is 0 and closes the server immediatly.
```java
final SimpleHttpServer server = SimpleHttpServer.create(8080)
server.start();
// ...
server.stop();
```

### Next: [Adding Contexts](Adding-Contexts)