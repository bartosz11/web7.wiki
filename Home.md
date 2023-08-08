# Welcome to web7 wiki!

## What is web7?

web7 is a small Java library for building small web applications built on top of Java's ServerSocket class. The main goal during its development is to have zero dependencies and full Java 7 compatibility (Android API 21 too).

## Example

```java
import one.bartosz.web7.WebServer;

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

You can get support on my [Discord server](https://discord.com/invite/FcFebUD9wG).

## Dependencies

As mentioned above, web7 has no runtime dependencies and requires Java 7 or above.

## Javadoc

Javadocs can be found [here](https://bartosz11.github.io/web7/javadoc).