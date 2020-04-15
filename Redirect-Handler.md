### Redirect Handler

This handler simply redirects the user to a different page, without leaving it in the history. The URL to redirect to is passed in the constructor of this handler.

**Example:**

```java
final HttpServer server = HttpServer.create(8080):
server.createContext(
    "/github",
    new RedirectHandler("https://github.com/")
);
```

If the user were to go to the `/github` page on your server it would redirect to `github.com`, but if they were to press the back button it would redirect to whatever page they were on before they got to the `/github` page; `/github` would not appear in the users history. This is the correct way to redirect users to a page instead of using javascript to redirect the user.

