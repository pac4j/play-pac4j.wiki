You need to define the callback endpoint (`CallbackController`) **only for web applications, that is for indirect clients**.

For indirect clients (like Facebook), the user is redirected to an external identity provider for login and then back to the application.
Thus, a callback endpoint is required in the application. It is managed by the `CallbackController` which has the following behaviour:

1) the credentials are extracted from the current request to fetch the user profile (from the identity provider) which is then saved in the web session

2) finally, the user is redirected back to the originally requested url (or to the `defaultUrl`).


The following parameters are available:

1) `defaultUrl` (optional): it's the default url after login if no url was originally requested (`/` by default)

2) `saveInSession` (optional) : it indicates whether the profile should be saved into the web session (`true` by default)

3) `multiProfile` (optional): it indicates whether multiple authentications (and thus multiple profiles) must be kept at the same time (`false` by default)

4) `defaultClient` (optional): it defines the default client to use to finish the login process if none is provided on the URL (not defined by default).


In the `routes` file:

```properties
GET    /callback    @org.pac4j.play.CallbackController.callback(request: Request)
```

In the `SecurityModule`:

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