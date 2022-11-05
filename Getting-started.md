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
3. Run the code and navigate to http://localhost:4334/ in your browser. You'll see "Hello World!". <br>
Let's explain what's going on here. First, we create a new WebServer instance listening on port 4334 and we're assigning it to webServer variable. 