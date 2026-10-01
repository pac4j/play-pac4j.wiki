These examples target **14.0.0** and the `OidcClient` configured in [Security configuration](https://github.com/pac4j/play-pac4j/wiki/Security-configuration).

## 1) Protect controller actions

Use the Java `Secure` annotation or the Scala `Security` trait. See the [pac4j security documentation](https://www.pac4j.org/docs/security-filter.html) for clients, authorizers and matchers.

### Java

```java
package controllers;

import org.pac4j.play.java.Secure;
import play.mvc.Controller;
import play.mvc.Result;

public class ProtectedController extends Controller {
    @Secure(clients = "OidcClient")
    public Result index() {
        return ok("Authenticated");
    }
}
```

### Scala

Bind `SecurityComponents` to `DefaultSecurityComponents` as shown in the security module, then:

```scala
package controllers

import javax.inject.Inject
import org.pac4j.core.profile.CommonProfile
import org.pac4j.play.scala.{Security, SecurityComponents}
import play.api.mvc.{AnyContent, BaseController}

class ProtectedController @Inject()(override val controllerComponents: SecurityComponents)
    extends BaseController with Security[CommonProfile] {
  def index = Secure("OidcClient") { implicit request: AuthenticatedRequest[AnyContent] =>
    Ok(profiles.map(_.getId).mkString(", "))
  }
}
```

The explicit `AuthenticatedRequest[AnyContent]` parameter type avoids ambiguity between Play's action and body-parser overloads in Scala 3.

For role checks, add `authorizers = "admin"` to `@Secure` or `Secure(...)`, using an authorizer registered in `Config` and roles assigned to the user's profile.

## 2) Protect URLs with `SecurityFilter`

For applications using Play's default filter loading, add this to `application.conf`:

```hocon
play.filters.enabled += "org.pac4j.play.filters.SecurityFilter"
```

If your application supplies its own `HttpFilters`, include the injected `SecurityFilter` in that filter list instead. Retain the Play filters your application needs. See [Play's filter configuration](https://www.playframework.com/documentation/3.0.x/Filters).

Example rules for the OIDC configuration:

```hocon
pac4j.security.rules = [
  # Public endpoints must precede the catch-all rule.
  { "/callback([?].*)?" = {} }
  { "/logout([?].*)?" = {} }
  { "/assets/.*" = {} }
  { "/health([?].*)?" = {} }
  { "/admin(/.*|[?].*)?" = {
      clients = "OidcClient"
      authorizers = "admin"
  } }
  { "/.*" = {
      clients = "OidcClient"
  } }
]
```

Rules match the **whole normalized path plus query string**. Repeated slashes in the path are collapsed; `/` does not need escaping. The patterns above explicitly allow query strings on the callback and logout URLs.

Rules are considered from top to bottom. The first matching pattern is selected. Adjacent entries with exactly the same pattern are grouped, and their non-empty configurations are applied in order. Each step receives request attributes and session changes from the preceding step. A refusal stops the chain; the controller runs only after all steps grant access.

Each configuration can specify `clients`, `authorizers` and `matchers`. A pac4j matcher controls whether that security step runs; it does not cause the filter to search for another URL pattern. An empty rule (`{}`) explicitly leaves that URL unprotected by this filter, and a URL with no matching rule also passes through. Use a catch-all rule when the rest of the application must be protected.

Both the filter and Scala secured actions propagate pac4j response headers, cookies and session changes to the final response. An unchanged session is not rewritten solely because security was applied.
