# web7 wiki


## What is web7?

web7 is a small Java library for building small web applications. The main goal during its development is to have zero dependencies and full Java 7 compatibility (Android API 21 too).

## Example

```java
public class ExampleApp {

    public static void main(String[] args) {
        WebServer webServer = new WebServer(4334);
        webServer.get("/", (request, response) -> {
            response.setBody("Hello World!");
        });
        webServer.start();
    }

}

```

More examples coming soon!

## Support 