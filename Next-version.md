**14.0.0 is the latest stable release.** Use `"org.pac4j" %% "play-pac4j" % "14.0.0"` for released applications; see [Dependencies](https://github.com/pac4j/play-pac4j/wiki/Dependencies).

## Development snapshots

The `master` branch contains ongoing development. For a snapshot build, use the project version declared in the [root POM](https://github.com/pac4j/play-pac4j/blob/master/pom.xml) when that version ends in `-SNAPSHOT`, together with the `_3` artifact.

Snapshot artifacts published by GitHub Actions are available from the Central Portal snapshots repository. To consume a published snapshot, add this resolver to `build.sbt` and replace the release version with its exact snapshot version:

```scala
resolvers += "Central Portal Snapshots" at "https://central.sonatype.com/repository/maven-snapshots/"
```

The snapshot resolver is not required for `14.0.0`. See [release notes](https://github.com/pac4j/play-pac4j/wiki/Release-notes) for published changes and the [migration guide](https://github.com/pac4j/play-pac4j/wiki/Migration-guide) for compatibility changes.
