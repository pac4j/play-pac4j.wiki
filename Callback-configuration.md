You need to define a callback endpoint using the `CallbackController` only for web applications (that is for `IndirectClient`). The callback endpoint must not be protected.

**>> Read the [documentation](http://www.pac4j.org/docs/callback-endpoint.html) to understand its behavior and the available options.**

It is defined in the `routes` file:

```properties
GET    /callback    @org.pac4j.play.CallbackController.callback(request: Request)
```

And in the `SecurityModule`:

*In Java:*

```java
CallbackController callbackController = new CallbackController();
callbackController.setDefaultUrl("/");
bind(CallbackController.class).toInstance(callbackController);
```

*In Scala:*

```scala
val callbackController = new CallbackController()
callbackController.setDefaultUrl("/")
bind(classOf[CallbackController]).toInstance(callbackController)
```

The default internal components of the `CallbackController` are: `PlayHttpActionAdapter.INSTANCE`, `DefaultCallbackLogic.INSTANCE`, `PlayContextFactory.INSTANCE` and the injected `sessionStore`.
