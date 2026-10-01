These instructions apply to **14.0.0**. Use the logout endpoint to end the application session and, when configured, the identity-provider session. Keep this endpoint outside the authentication filter so that it also works after a session has expired.

See the [pac4j logout documentation](https://www.pac4j.org/docs/logout-endpoint.html) for the available options.

In `conf/routes`:

```routes
POST    /logout    @org.pac4j.play.LogoutController.logout(request: Request)
```

For a browser application, submit logout using a POST form with Play's CSRF token when its CSRF filter is enabled. `localLogout`, `destroySession`, `centralLogout` and `logoutUrlPattern` can be configured on the controller.

The [security module examples](https://github.com/pac4j/play-pac4j/wiki/Security-configuration) already bind this controller. To customize that binding, use the following in `configure()`:

### Java

```java
final var controller = new org.pac4j.play.LogoutController();
controller.setDefaultUrl("/");
controller.setDestroySession(true);
bind(org.pac4j.play.LogoutController.class).toInstance(controller);
```

### Scala

```scala
val controller = new org.pac4j.play.LogoutController()
controller.setDefaultUrl("/")
controller.setDestroySession(true)
bind(classOf[org.pac4j.play.LogoutController]).toInstance(controller)
```

The controller receives the shared pac4j `Config` through Play injection. Configure its session store with `config.setSessionStoreFactory(...)` in the security module.
