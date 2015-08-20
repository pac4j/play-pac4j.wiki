**Version 2.0.0**:
- Fully based on dependency injection
- Based on pac4j v1.8
- Supports authorizations
- Supports REST authentications (LDAP, JWT, MongoDB, SQL databases)
- Supports application logout
- Allows specific data store
- Allows specific HTTP action handling

**Version 1.5.0**:
- Upgrade to Play 2.4 (Java 8)
- New SecurityCallbackController class, SecureController class and Security trait to replace the old CallbackController, JavaController and ScalaController

**Version 1.4.0**:
- Update to pac4j v1.7 (OpenID Connect + Strava - Google OpenID)
- Support direct authenticated calls in Java

**Versions 1.2.3 & 1.1.5**:
- Update to pac4j v1.7 (OpenID Connect + Strava - Google OpenID)

**Version 1.3.0:**
- Update to pac4j 1.6.0 (new Google App Engine module, support for Yahoo with OpenID, Support for ORCiD / OAuth)
- Upgrade to Java 6
- Support for Play 2.3

**Versions 1.2.2 & 1.1.4:**
- Update to pac4j 1.6.0 (new Google App Engine module, support for Yahoo with OpenID, Support for ORCiD / OAuth)
- Upgrade to Java 6

**Versions 1.1.3 & 1.2.1:**
- Add Bitbucket support

**Version 1.2.0:**
- Upgraded for Play 2.2
- Callback urls can be dynamically computed according to the current host and port
- remove myopenid.com support
- add Paypal and vk.com support
- add Foursquare support

**Version 1.1.2:**
- Callback urls can be dynamically computed according to the current host and port
- remove myopenid.com support
- add Paypal and vk.com support

**Version 1.1.1:**
- Update to pac4j 1.4.1 : new LinkedIn OAuth 2.0 and Google OpenID providers
- A previous authentication is not overriden by a new failed one (like Spring Security's behaviour)
- Handle AJAX requests properly to return 401 error code instead of redirection to the provider (login page)

**Version 1.1.0:**
- Switch to pac4j 1.4.0 : add CAS, OpenID and HTTP supports

**Version 1.0.0:**
- This is the first version of the library
- Support of DropBox, Facebook, GitHub, Google, LinkedIn, Twitter, Windows Live, WordPress and Yahoo