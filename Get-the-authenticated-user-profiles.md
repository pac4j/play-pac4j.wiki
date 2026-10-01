## 1) Read profiles through the configured factories

Use the current request and the `SessionStoreFactory` from your pac4j `Config`. This retrieves profiles using the same store as authentication. See the [ProfileManager documentation](https://www.pac4j.org/docs/profile-manager.html).

### Java

```java
package controllers;

import javax.inject.Inject;
import org.pac4j.core.adapter.FrameworkAdapter;
import org.pac4j.core.config.Config;
import org.pac4j.play.PlayWebContext;
import org.pac4j.play.context.PlayFrameworkParameters;
import org.pac4j.play.java.Secure;
import play.mvc.Controller;
import play.mvc.Http;
import play.mvc.Result;

public class ProfileController extends Controller {
    private final Config config;

    @Inject
    public ProfileController(Config config) {
        this.config = config;
    }

    @Secure(clients = "OidcClient")
    public Result profile(Http.Request request) {
        FrameworkAdapter.INSTANCE.applyDefaultSettingsIfUndefined(config);
        final var parameters = new PlayFrameworkParameters(request);
        final var context = (PlayWebContext) config.getWebContextFactory().newContext(parameters);
        final var store = config.getSessionStoreFactory().newSessionStore(parameters);
        final var manager = config.getProfileManagerFactory().apply(context, store);
        final var result = manager.getProfile()
                .map(profile -> ok(profile.getId()))
                .orElseGet(() -> unauthorized("No authenticated profile"));
        return context.supplementResponse(result);
    }
}
```

The `routes` entry for this Java action must include its request argument, for example `GET /profile controllers.ProfileController.profile(request: Request)`.

### Scala

Within `Secure`, profiles are already available on the authenticated request:

```scala
package controllers

import javax.inject.Inject
import org.pac4j.core.profile.CommonProfile
import org.pac4j.play.scala.{Security, SecurityComponents}
import play.api.mvc.{AnyContent, BaseController}

class ProfileController @Inject()(override val controllerComponents: SecurityComponents)
    extends BaseController with Security[CommonProfile] {
  def profile = Secure("OidcClient") { implicit request: AuthenticatedRequest[AnyContent] =>
    profiles.headOption match {
      case Some(profile) => Ok(profile.getId)
      case None => Unauthorized("No authenticated profile")
    }
  }
}
```

For manual profile operations outside `Secure`, create `PlayFrameworkParameters(request)`, obtain the context and session store from `Config`'s factories, and use `config.getProfileManagerFactory.apply(context, store)`, as in Java. Apply any resulting context response changes with `PlayWebContext.supplementResponse`.

## 2) Read profiles in a Twirl template

`Pac4jScalaTemplateHelper` uses the configured `Config` and session store factory. Add this binding to the Scala security module's `configure()` method:

```scala
bind(classOf[org.pac4j.play.scala.Pac4jScalaTemplateHelper[org.pac4j.core.profile.CommonProfile]])
```

Inject the helper into the controller and make it implicit for the template call:

```scala
package controllers

import javax.inject.Inject
import org.pac4j.core.profile.CommonProfile
import org.pac4j.play.scala.{Pac4jScalaTemplateHelper, Security, SecurityComponents}
import play.api.mvc.{AnyContent, BaseController}

class TemplateController @Inject()(
    override val controllerComponents: SecurityComponents,
    helper: Pac4jScalaTemplateHelper[CommonProfile]
) extends BaseController with Security[CommonProfile] {
  implicit val templateHelper: Pac4jScalaTemplateHelper[CommonProfile] = helper

  def index = Secure("OidcClient") { implicit request: AuthenticatedRequest[AnyContent] =>
    Ok(views.html.profile("Profile"))
  }
}
```

In `app/views/profile.scala.html`:

```scala
@import org.pac4j.core.profile.CommonProfile
@import org.pac4j.play.scala.Pac4jScalaTemplateHelper
@import play.api.mvc.RequestHeader
@(title: String)(implicit helper: Pac4jScalaTemplateHelper[CommonProfile], request: RequestHeader)

<h1>@title</h1>
@for(profile <- helper.getCurrentProfile) {
  <p>Hello @profile.getUsername</p>
}
```

The helper also exposes `getCurrentProfiles` and `isAuthorized("admin")` for registered authorizers.
