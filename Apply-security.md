### 1) Protect methods (`Secure`)

You can protect (authentication + authorizations) the urls of your Play application by using the `Secure` annotation/function. It has the following behaviour:

1) If the HTTP request matches the `matchers` configuration (or no `matchers` are defined), the security is applied. Otherwise, the user is automatically granted access.

2) First, if the user is not authenticated (no profile) and if some clients have been defined in the `clients` parameter, a login is tried for the direct clients.

3) Then, if the user has a profile, authorizations are checked according to the `authorizers` configuration. If the authorizations are valid, the user is granted access. Otherwise, a 403 error page is displayed.

4) Finally, if the user is still not authenticated (no profile), he is redirected to the appropriate identity provider if the first defined client is an indirect one in the `clients` configuration. Otherwise, a 401 error page is displayed.


The following parameters are available:

1) `clients` (optional): the list of client names (separated by commas) used for authentication:
- in all cases, this filter requires the user to be authenticated. Thus, if the `clients` is blank or not defined, the user must have been previously authenticated
- if the `client_name` request parameter is provided, only this client (if it exists in the `clients`) is selected.

2) `authorizers` (optional): the list of authorizer names (separated by commas) used to check authorizations:
- if the `authorizers` is blank or not defined, no authorization is checked and only the `csrfCheck` authorizer is applied
- the following authorizers are available by default (without defining them in the configuration):
  * `isFullyAuthenticated` to check if the user is authenticated but not remembered, `isRemembered` for a remembered user, `isAnonymous` to ensure the user is not authenticated, `isAuthenticated` to ensure the user is authenticated (not necessary by default unless you use the `AnonymousClient`)
  * `csrfCheck` to check that the CSRF token has been sent as the `pac4jCsrfToken` header or parameter in a POST request.

3) `matchers` (optional): the list of matcher names (separated by commas) that the request must satisfy to check authentication/authorizations:
- if the `matchers` is blank or not defined, it is satisfied and the `securityHeaders,csrfToken` matchers are applied
- the following matchers are available by default (without defining them in the configuration):
  * `hsts` to use the `StrictTransportSecurityMatcher` authorizer, `nosniff` for `XContentTypeOptionsMatcher`, `noframe` for `XFrameOptionsMatcher`, `xssprotection` for `XSSProtectionMatcher`, `nocache` for `CacheControlMatcher` or `securityHeaders` for the five previous authorizers
  * `csrfToken` to use the `CsrfTokenGeneratorMatcher` with the `DefaultCsrfTokenGenerator` (it generates a CSRF token and saves it as the `pac4jCsrfToken` request attribute and in the `pac4jCsrfToken` cookie)
  * `allowAjaxRequests` to allow CORS requests
  * `get`, `put`, `post`, `delete` to allow the associated HTTP methods.

4) `multiProfile` (optional): it indicates whether multiple authentications (and thus multiple profiles) must be kept at the same time (`false` by default).

For example in your controllers:

*In Java:*

```java
@Secure(clients = "FacebookClient")
public Result facebookIndex() {
  return protectedIndexView();
}
```

*In Scala:*

```scala
import org.pac4j.play.scala.Security

class MyController @Inject()(val controllerComponents: SecurityComponents) extends MyBaseController with Security[CommonProfile] {
  def facebookIndex = Secure("FacebookClient") { implicit request =>
    Ok(views.html.protectedIndex(profiles))
  }
}
```

### 2) Protect URLs via the `SecurityFilter`

In order to protect multiple urls at the same time, you can configure the `SecurityFilter`. You need to configure your application to include the `SecurityFilter` as follows:

First define a `Filters` class in your application (if you have not yet done so).

*In Java:*

```java
package filters;

import org.pac4j.play.filters.SecurityFilter;
import play.http.HttpFilters;
import play.mvc.EssentialFilter;

import javax.inject.Inject;

public class Filters implements HttpFilters {

    private final SecurityFilter securityFilter;

    @Inject
    public Filters(SecurityFilter securityFilter) {
        this.securityFilter = securityFilter;
    }

    @Override
    public EssentialFilter[] filters() {
        return new EssentialFilter[] { securityFilter.asJava() };
    }
}
```

*In Scala:*

```scala
package filters

import javax.inject.Inject
import org.pac4j.play.filters.SecurityFilter
import play.api.http.HttpFilters

class Filters @Inject()(securityFilter: SecurityFilter) extends HttpFilters {

  def filters = Seq(securityFilter)

}
```

Then tell your application to use the filters in `application.conf`:

    play.http.filters = "filters.Filters"

See for more information on the use of filters in Play the [Play documentation on Filters](https://www.playframework.com/documentation/2.6.x/ScalaHttpFilters).

Rules for the security filter can be supplied in application.conf. An example is shown below. It
consists of a list of filter rules, where the key is a regular expression that will be used to
match the url. Make sure that the / is escaped by \\ to make a valid regular expression.

For each regex key, there are three subkeys: `authorizers`, `clients` and `matchers`. Here you can define the
correct values, like you would supply to the `RequireAuthentication` method in controllers. There
two exceptions: `authorizers` can have two special values: `_authenticated_` and `_anonymous_`.

`_anonymous_` will disable authentication and authorization for urls matching the regex.
`_authenticated_` will require authentication, but will set clients and authorizers both to `null`.

Rules are applied top to bottom. The first matching rule will define which clients and authorizers
are used. When not provided, the value will be `null`.

    pac4j.security.rules = [
      # Admin pages need a special authorizer and do not support login via Twitter.
      {"/admin/.*" = {
        authorizers = "admin"
        clients = "FormClient"
      }}
      # Rules for the REST services. These don't specify a client and will return 401
      # when not authenticated.
      {"/restservices/.*" = {
        authorizers = "_authenticated_"
      }}
      # The login page needs to be publicly accessible.
      {"/login.html" = {
        authorizers = "_anonymous_"
      }}
      # 'Catch all' rule to make sure the whole application stays secure.
      {".*" = {
        authorizers = "_authenticated_"
        clients = "FormClient,TwitterClient"
        matchers = "excludedPath"
      }}
    ]


### 3) Working with Deadbolt

While the `play-pac4j` security library can handle authorizations on its own, [Deadbolt](http://deadbolt.ws) is a famous and much used library for authorizations. So you can use it seamlessly with `play-pac4j`.

You need to bind the Deadbolt `HandlerCache` to the `Pac4jHandlerCache` (in your `SecurityModule`):

Also `pac4j` does not require a linked of permissions with roles, you must bind a `Pac4jRoleHandler` handler to correct use of `@RoleBasedPermissions` action.

*In Java:*

```java
import org.pac4j.play.deadbolt2.*;
import be.objectify.deadbolt.java.cache.HandlerCache;

bind(Pac4jRoleHandler.class).to(MyCustomRoleHandler.class);
bind(HandlerCache.class).to(Pac4jHandlerCache.class);
```

*In Scala:*

```scala
import org.pac4j.play.scala.deadbolt2._
import be.objectify.deadbolt.scala.cache.HandlerCache

bind(classOf[Pac4jRoleHandler]).to(classOf[SimpleRoleHandler]) // or MyCustomRoleHandler
bind(classOf[HandlerCache]).to(classOf[Pac4jHandlerCache])
```

Thus, everytime you use a *Deadbolt* handler, the *Deadbolt* subject will be automatically built from the current *pac4j* authenticated user profile, the key used to get the appropriate handler will represent the `clients` parameter used to perform the *pac4j* authentication (like in the `Secure` annotation).

*In Java:*

Example to secure an action in a controller:

```java
@SubjectPresent
```

Example to secure an action in a controller and start a Facebook login process if not authenticated:

```java
@SubjectPresent(handlerKey = "FacebookClient", forceBeforeAuthCheck = true)
```

*In Scala:*

```scala
import org.pac4j.play.scala.deadbolt2.ClientsHandlerKey

somewhereNeeds.key(ClientsHandlerKey("FacebookClient"))
```
