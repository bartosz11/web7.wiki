# WebServer class 

## Constructors

WebServer class currently has two constructors. Both allow you to define port your app will be listening for connections on, but one of them allows you to customize amount of request handler threads. I explained it in the [FAQ](https://github.com/bartosz11/web7/wiki/FAQ#why-is-web7-creating-6-threads-by-default).

## Defining routes

WebServer class has methods that allow you to define routes for all HTTP methods except CONNECT. All methods except ``trace()`` expect a handler, if it's null then the response will be 200 OK with no custom response body and headers. If you want a route to accept all HTTP methods, use ``any()`` method to define it. You can define routes with path variables like this:
```java
  webServer.get("/greet/$name", (request, response) -> {
    response.setBody("Hello " + request.getPathVariable("name") + "!");
  });
```

## Removing routes

You can remove routes at runtime with unmap() method. The following code creates a route that gets unmapped after one use:
```java
  webServer.post("/unmapme", (request, response) -> {
    webServer.unmap("/unmapme");
  });
```
Note that the routes need to be identical. So, if you declared a route as "/user/$id", you also need to use "/user/$id" to unmap it.

## 404 and 405 handlers

You can set custom handlers if path wasn't found, or client used wrong request method with ``setRouteNotFoundHandler()`` and ``setMethodNotAllowedHandler()`` methods. They expect WebEndpointHandler, so you get Request and Response object you can work with. Note that if route wasn't found, ``request.getEndpointData()`` will return null. If you want to check what client tried to request, use ``request.getPath()``.

## Request filtering

[[See this.|Request-filtering]]

## Stopping web server

You can stop the web server using the ``stop()`` method. Note that you can't start a web server again if it was shut down.