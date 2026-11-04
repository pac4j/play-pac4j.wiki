### -> 14.0.1

- Use **Scala 3.10.0 or later**: this release is compiled with Scala 3.10.0 and cannot be used from a Scala 3.9 build. Set `scalaVersion := "3.10.0"` in Java applications too. Align your additional pac4j modules at **6.6.1**.
- `SecurityFilter` rules are now matched against the normalized path only; the query string is ignored. A rule that relied on matching the query string no longer applies. Suffixes like `([?].*)?` that accepted a query string are no longer needed, but remain harmless.

### -> 14.0.0

- Use **JDK 17 or later, Play 3.0 and Scala 3.9.0 LTS**. This release is built and tested with Play **3.0.12** and pac4j **6.5.9**; align your additional pac4j modules at **6.5.9**.
- Replace the old Play-suffixed version with `"org.pac4j" %% "play-pac4j" % "14.0.0"`. Version 14 has one artifact, **`play-pac4j_3`**, containing both Java and Scala APIs. Set `scalaVersion := "3.9.0"` in Java applications too. Play 2.x and Scala 2 applications must migrate their build before adopting v14.
- Apply the Jackson dependency exclusion shown in [Dependencies](https://github.com/pac4j/play-pac4j/wiki/Dependencies) to additional pac4j modules, so their transitive databind does not conflict with Play's Jackson modules.
- Retain Play 3.0.12's **Guice 6.0.0** dependency. Guice 7 is incompatible with its `javax.inject` integration.
- Continue to configure the session store through **`config.setSessionStoreFactory(...)`**. Binding `SessionStore` in Guice alone is insufficient; see the updated [Java and Scala examples](https://github.com/pac4j/play-pac4j/wiki/Security-configuration).
- **Inject `PlayCookieSessionStore` through Play** to derive its encryption key from `play.http.secret.key`. Keep that secret stable and shared by all nodes. For manual construction, pass a `DataEncrypter` with a persistent shared key or call `setDataEncrypter(...)`; an unconfigured no-argument store now fails explicitly when encryption/decryption is needed.
- Existing cookie sessions encrypted with the former randomly generated keys cannot be read by the new default key. They are discarded and affected users must sign in again. Unreadable pac4j session data no longer causes a decryption error to fail the request. Changing Play's application secret can also invalidate Play's outer session cookie.
- Scala secured actions and `SecurityFilter` now apply pac4j response headers, cookies and session changes. Chained rules receive the request state produced by preceding rules. Session updates/removals are merged with the controller response while preserving explicit controller changes.
- Explicit cookie deletion or renewal is honored even when the value is unchanged; `SameSite` policies are copied to response cookies. Bracketed IPv6 hosts are handled correctly, with or without a port.

See [Dependencies](https://github.com/pac4j/play-pac4j/wiki/Dependencies) for complete build settings. The earlier migration notes below remain relevant when skipping major versions.

### -> 13.x

- `JdkAesDataEncrypter` replaces `ShiroAesDataEncrypter`

### -> 12.x

Version 6.x of pac4j and JDK 17 are now required.

Deadbolt is no longer supported.

The Play `SessionStore` is no longer binded with Guice, but defined via the `config.setSessionStoreFactory` method.

### -> 11.0.0-x

Version 5.x of pac4j is now required. JDK 11 is required too.

The `multiProfile` and `saveInSession` options are now removed from the controllers and handled at the `Client` level.

The custom `PlaySessionStore` has been replaced by the regular `SessionStore`.

The `PlayCookieSessionStore` storage design has been refactored to reduce the size taken in the Play session.

### 9.x -> 10.x

Play 2.8 is now used instead of Play 2.7.

### -> 9.x

Version 4.x of pac4j is now required.

You no longer need to define a Play `HttpActionAdapter` at the `config` level as the `PlayHttpActionAdapter.INSTANCE` is used by default (except for Deadbolt). You may also set specific `Result`s via the `PlayHttpActionAdapter`.

The specific keywords: `_anonymous_` and `_authenticated_` have been removed from the `SecurityFilter`. The regular pac4j capabilities must be used.

The callback and logout controllers definition in the `routes` file must now include the `request`:

```
GET         /callback                         @org.pac4j.play.CallbackController.callback()
POST        /callback                         @org.pac4j.play.CallbackController.callback()
GET         /logout                           @org.pac4j.play.LogoutController.logout()
```

becomes

```
GET         /callback                         @org.pac4j.play.CallbackController.callback(request: Request)
POST        /callback                         @org.pac4j.play.CallbackController.callback(request: Request)
GET         /logout                           @org.pac4j.play.LogoutController.logout(request: Request)
```

### -> 7.x

The `DefaultHttpActionAdapter` is deprecated and should be replaced by the `PlayHttpActionAdapter` which is the same component except the name.

### 4.x -> 5.x

The `play-pac4j` library has been renamed as `play-pac4j_2.11` when built with Scala 2.11 and as `play-pac4j_2.12` when built with Scala 2.12.

Scala trait `Security` was revamped to be more consistent with actions and action builders in Play 2.6.

 - removed function `List[P]=>Action[AnyContent]` and replaced by `AuthenticatedRequest` encapsulating the request and the list of profiles
 - introduced support of any content type not only `AnyContent`
 - `Secure` method no longer returns an `Action`, it returns instance of `ActionBuilder` instead. That enables use of a standard simple action as well
   as use of any parser or even produce an asynchronous result.
 - introduced `SecurityComponents` extending `ControllerComponents` to ease injection of dependencies
 - for backward compatibility, introduced a method `profiles` accepting implicit `AuthenticatedRequest` and returning `List[P]`

### 3.0.0 -> 4.0.0 (Play 2.6)

The `Security` trait extends the `BaseController` and thus, the `controllerComponents` must be injected. The `HttpExecutionContext` no longer needs to be injected into the `Security` trait.

### 2.5.x / 2.6.x -> 3.0.0

The `ApplicationLogoutController` has been renamed as `LogoutController` and the `PlayCacheStore` as `PlayCacheSessionStore`.

### 2.4.0 (Play 2.5) -> 2.5.0 (Play 2.5)

The `SecurityModule` class needs to bind the `PlaySessionStore` to the `PlayCacheStore`.

The `PlayWebContext` needs a `PlaySessionStore`, see examples at heading 5 (Get the user profile (`ProfileManager`)).

### 2.1.0 (Play 2.4) / 2.2.0 (Play 2.5) -> 2.3.0 (Play 2.4) / 2.4.0 (Play 2.5)

The `RequiresAuthentication` annotation and function have been renamed as `Secure` with the `clients` and `authorizers` parameters (instead of `clientName` and `authorizerName`).

The `UserProfileController` class and the `getUserProfile` method in the `Security`  trait no longer exist and the `ProfileManager` must be used instead.

The `ApplicationLogoutController` behaviour has slightly changed: even without any `url` request parameter, the user will be redirected to the `defaultUrl` if it has been defined

### 2.0.1 -> 2.1.0

The separate Scala and Java projects have been merged. You need to change the dependency `play-pac4j-java` or `play-pac4j-scala` to simply `play-pac4j`.

The `getUserProfile` method of the `Security` trait returns a `Option[CommonProfile]` instead of just a `UserProfile`.

### 2.0.0 -> 2.0.1

The `DataStore` concept is replaced by the pac4j `SessionStore` concept. The `PlayCacheStore` does no longer need to be bound in the security module. A new session store could be defined using the `config.setSessionStore` method.

The `DefaultHttpActionAdapter` does not need to be bound in the security module, but must to be set using the `config.setHttpActionAdapter` method.
