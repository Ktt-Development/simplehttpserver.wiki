## Executor

For a server to be multithreaded the executor must be changed to one that processes threads in parallel. The executor can be changed using `SimpleHttpServer#setExecutor(Executor)`.

To process a fixed amount of simultaneous threads you can use [`Executors#newFixedThreadPool(int)`](https://docs.oracle.com/javase/1.5.0/docs/api/java/util/concurrent/Executors.html#newFixedThreadPool(int)).

To process an unlimited amount of simultaneous threads you can use [`Executors#newCachedThreadPool()`](https://docs.oracle.com/javase/1.5.0/docs/api/java/util/concurrent/Executors.html#newCachedThreadPool()).
