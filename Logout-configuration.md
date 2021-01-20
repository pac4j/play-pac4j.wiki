You need to define a logout endpoint using the `LogoutController` to handle logout.

**>> Read the [documentation](http://www.pac4j.org/docs/logout-endpoint.html) to understand its behavior and the available options.**

It is defined in the `routes` file:

```properties
GET     /logout     @org.pac4j.play.LogoutController.logout(request: Request)
```

And in the `SecurityModule`:

*In Java:*

```java
LogoutController logoutController = new LogoutController();
logoutController.setDefaultUrl("/");
bind(LogoutController.class).toInstance(logoutController);
```

*In Scala:*

```scala
val logoutController = new LogoutController()
logoutController.setDefaultUrl("/")
bind(classOf[LogoutController]).toInstance(logoutController)
```

The default internal components of the `LogoutController` are: `PlayHttpActionAdapter.INSTANCE`, `DefaultLogoutLogic.INSTANCE`, `PlayContextFactory.INSTANCE` and the injected `sessionStore`.
