# Getting started

## Creating a hello world endpoint

1. [[Set up a project if you haven't already.|Project-setup]] 
2. Open your main class and write this in your main method:
```java
  WebServer webServer = new WebServer(4334);
  webServer.get("/", (request, response) -> {
    response.setBody("Hello World!");
  });
  webServer.start();
```
3. Run the code and navigate to http://localhost:4334/ in your browser. You'll see "Hello World!".

Let's explain what's going on here. First, we create a new WebServer instance listening on port 4334 and we're assigning it to webServer variable. Then, we're defining a request mapping for path "/" and its request handler. Request handler only sets "Hello World!" as response body. Response gets sent automatically, we don't have to trigger that. The next line just starts the web server. Request mappings don't have to be added before starting web server.