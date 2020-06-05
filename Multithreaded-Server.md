## Executor

For a server to be multithreaded the executor must be changed to one that processes threads in parallel. The executor can be changed using [`SimpleHttpServer#setExecutor(Executor)`](https://www.kttdevelopment.com/repository/simplehttpserver/docs/com/kttdevelopment/simplehttpserver/SimpleHttpServer.html#setExecutor(java.util.concurrent.Executor)).

To process a fixed amount of simultaneous threads you can use [`Executors#newFixedThreadPool(int)`](https://docs.oracle.com/javase/1.5.0/docs/api/java/util/concurrent/Executors.html#newFixedThreadPool(int)).

To process an unlimited amount of simultaneous threads you can use [`Executors#newCachedThreadPool()`](https://docs.oracle.com/javase/1.5.0/docs/api/java/util/concurrent/Executors.html#newCachedThreadPool()).

## Multithreaded server is not processing requests in parallel.

Requests to the same context will not run in parallel for a user that is accessing the same page more than once. This issue is caused by the browser, where it will not send duplicate requests to the same context to the server at the same time. 

This is better explained [here](https://stackoverflow.com/a/58676470).

This issue can be resolved by using Internet Explorer or Microsoft Edge.