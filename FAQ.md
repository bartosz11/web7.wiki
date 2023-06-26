# FAQ

## Why is it called web7?

Because it is a library for creating web apps (mostly APIs) meant to be compatible with Java 7.

## Why did you make it?

I made it because there isn't any micro framework working with Android API 21, they all just require Java 8 because of Jetty/Tomcat. It's also fun to maintain a project like this.

## Why is the syntax so similar to [Spark](https://sparkjava.com)?

~~because why not~~ It is inspired by Spark because I really enjoyed working with it when I had to build something smaller, and I just like simplicity. It isn't the same as Spark's syntax though.

## Why can't I change the names of request and response variables in endpoint handlers?

The handler under the hood is an interface containing a single method, not a BiConsumer or something like that. This still allows you to use lambda expressions if you're using Java 8 or above, but you're a bit limited. This is unlikely to be changed anytime soon due to compatibility with Java 7.

## Why is web7 creating 6 threads by default?

web7 will always require at least 2 threads - main thread assigning requests to handler threads and at least 1 handler thread. You can change amount of handler threads using one of WebServer's constructors. if you use ``new WebServer(8080, 3)`` instead of ``new WebServer(8080)`` only 3 handler threads will be spawned.

## Can I change the value of Server header?

Even though this is very easy to implement, it isn't a planned feature and probably won't be added anytime soon. If you don't like it, you can use nginx or any other proxy software to hide it.

## Am I limited to Java 7 features? Do I need to use Java 7?

You should use Java 8 or above if you can. You shouldn't be limited to Java 7 features; lambda expressions work fine with handlers and filters. If you want to use some List or HashMap web7 provides with a getter, streams should work with them if you're using Java 8 or above.

## Why am I getting "Index 0 out of bounds for length 0" when sending a request using Postman?

Update: I managed to get it fixed. This section will remain here for "reference". <br>
For some reason Postman opens 2 connections to the socket server: one before the request and one with the actual HTTP request. The first connection doesn't contain anything, so nothing can be read and parsed, the second one gets parsed as usual and user's request filters and handlers get invoked, so you can work on it. I don't think there's a setting in Postman that allows you to stop it from doing that. You can completely ignore the stack trace. (as long it doesn't appear in production with a different client?)


If you have any ideas for questions that can be added here, you can DM me on Discord.