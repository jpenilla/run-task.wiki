Run tasks aren't only for starting a server to play around on. Because they're ordinary Gradle tasks, a build can run a
server unattended, let a plugin do some work, then check or use the result. run-task has nothing specific for this; it's
built from the same task options as everything else.

Here are two examples from real projects. They show one way to do it, not the only one; adapt them to your build.

## Smoke tests in CI

Start the server with your plugin, and fail the build if the plugin doesn't enable. The plugin writes a marker file when
it enables and shuts the server down; the build deletes the marker in `doFirst` and fails in `doLast` if it's missing.

The plugin:

```java
@Override
public void onEnable() {
  // ... normal startup ...
  if (Boolean.getBoolean("myplugin.smokeTest")) {
    try {
      new File("smoke-test-passed").createNewFile(); // The working directory is the run directory
    } catch (IOException e) {
      throw new UncheckedIOException(e);
    }
    getServer().getScheduler().runTask(this, () -> getServer().shutdown());
  }
}
```

The build, enabled with `-PsmokeTest=true` so `runServer` works normally otherwise:

```kotlin
tasks.runServer {
  minecraftVersion("26.3")
  if (providers.gradleProperty("smokeTest").isPresent) {
    // A throwaway directory, so the test always starts from a clean state
    runDirectory(layout.buildDirectory.dir("smokeTest").get().asFile)
    systemProperty("myplugin.smokeTest", true)
    val marker = layout.buildDirectory.file("smokeTest/smoke-test-passed")
    val eula = layout.buildDirectory.file("smokeTest/eula.txt")
    doFirst {
      marker.get().asFile.delete()
      eula.get().asFile.apply { parentFile.mkdirs() }.writeText("eula=true\n")
    }
    doLast {
      check(marker.get().asFile.exists()) { "Smoke test failed, check the server log" }
    }
  }
}
```

In CI, run `./gradlew runServer -PsmokeTest=true` with a timeout, in case the server never stops. Run it several times
with different properties to test different configurations, such as each storage backend your plugin supports.

[Carbon](https://github.com/Hexaoxide/Carbon/blob/trunk/paper/build.gradle.kts) smoke tests every storage backend
this way, with databases from GitHub Actions service containers
([workflow](https://github.com/Hexaoxide/Carbon/blob/trunk/.github/workflows/build.yml)).

## Generating content with a server

A build can also use servers as tools. squaremap builds its online demo map with run tasks: for each demo server, a
task prepares a fresh run directory (`server.properties` with a fixed seed, plugin configs, datapacks), then two
`RunServer` tasks run it with a helper plugin, first to pre-generate the world with Chunky and then to render it with
squaremap. Each run ends by writing a result file, and a final task assembles the rendered maps into one site.

See [squaremap's demo build](https://github.com/jpenilla/squaremap/blob/master/demo/build.gradle.kts).

## Other ideas

- Put test-only code in a small helper plugin built in the same project and added with `pluginJars`, so your real
  plugin stays clean.
- Run the server through a [[launch script|Launch-Scripts]] and do the checks after it exits, since `doLast` runs before
  the server starts there.
