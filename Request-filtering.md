# Request filtering (middlewares)

Request filters (also known as middlewares in other frameworks) are functions that can run before and after processing each request. You can create request filters by implementing RequestFilter interface. [[WebServer class]] has 6 functions that allow adding them. [I made a flowchart showing when filters run.](https://raw.githubusercontent.com/bartosz11/web7/master/img/request-flowchart.svg) Here's a dummy filter we'll be referring to on this page.

```java
public class MyRequestFilter implements RequestFilter {

  public void filter(Request request, Response response) {
    System.out.println("Received request from "+request.getRemoteAddress().getHostAddress());
  }

}
```

## Adding filters

The above filter can be added like this:
```java 
  MyRequestFilter requestFilter = new MyRequestFilter();
  webServer.addBeforeRequestFilter(requestFilter);
```

Filters can also be lambda expressions: 
```java
  webServer.addBeforeRequestFilter((request, response) -> System.out.println("Received request from "+request.getRemoteAddress().getHostAddress()));
```

``addBeforeRequestFilter()`` isn't the only method you can use to add request filters. You can read about all of them below.

---
### WebServer.addBeforeRequestFilter(RequestFilter filter)

This method adds a request filter running before handling each request with a handler at the end of the list. It'll run as last filter before processing a request.

---
### WebServer.addBeforeRequestFilterBefore(RequestFilter filter, RequestFilter before) 

This method adds a request filter running before handling each request with a handler before specified filter. It'll run earlier than filter given 
as "before" parameter.

---
### WebServer.addBeforeRequestFilterAfter(RequestFilter filter, RequestFilter after) 

This method adds a request filter running before handling each request with a handler after specified filter. It'll run later than filter given as "after" parameter.

---
### WebServer.addAfterRequestFilter(RequestFilter filter)

This method adds a request filter running after handling each request with a handler at the end of the list. It'll run as last filter after processing a request.

---
### WebServer.addAfterRequestFilterBefore(RequestFilter filter, RequestFilter before) 

This method adds a request filter running after handling each request with a handler before specified filter. It'll run earlier than filter given 
as "before" parameter.

---
### WebServer.addBeforeRequestFilterAfter(RequestFilter filter, RequestFilter after) 

This method adds a request filter running after handling each request with a handler after specified filter. It'll run later than filter given as "after" parameter.