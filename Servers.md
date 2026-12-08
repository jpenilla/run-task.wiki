Run tasks download the server or proxy for the version you set, or run a jar you provide.

## Versions and builds

Set the version with the shorthand for your platform, like `minecraftVersion("26.3")`. Run tasks use the latest build
for that version unless you pick one:

```kotlin
tasks.runServer {
  minecraftVersion("26.3")
  build(100)
}
```

With [paperweight-userdev](https://github.com/PaperMC/paperweight) applied, `runServer` uses the dev bundle's Minecraft
version by default.

## Checking for new builds

When `build` is the latest build, run tasks check for a newer one at most once an hour. To change how often, set the
`xyz.jpenilla.run-task.updateCheckFrequency`
[Gradle property](https://docs.gradle.org/current/userguide/build_environment.html#sec:project_properties) to a number
and a unit (`d`, `h`, `m`, or `s`):

```properties
# gradle.properties
xyz.jpenilla.run-task.updateCheckFrequency=1d
```

- `--refresh-dependencies` checks right away.
- `--offline` uses the latest build already downloaded.

## Your own server jar

To run a jar instead of downloading one, such as a server you built yourself, set it with `runJar(file)`. A single jar
is run with `java -jar`; to run a classpath of several jars, add them to `runClasspath` and set `mainClass`.

```kotlin
tasks.runServer {
  minecraftVersion("26.3") // Still needed by RunServer, to choose how to load plugins
  runJar(file("servers/paper-local.jar"))
}
```

`runClasspath` is a file collection, like `pluginJars`, so it accepts anything Gradle can resolve to files: files, task
outputs, configurations, and providers of any of these. For example, to run a server from a Maven repository:

```kotlin
val serverJar = configurations.register("serverJar") {
  isTransitive = false
}

dependencies {
  "serverJar"("com.example:my-server:1.0.0")
}

tasks.runServer {
  minecraftVersion("26.3")
  runClasspath.from(serverJar)
}
```

## Paper changes

If you're working on a change to Paper itself, such as a pull request, and want to try it with a plugin, publish a dev
bundle from your Paper checkout to Maven Local and use it with paperweight-userdev. Its `runDevBundleServer` task runs
the server from your dev bundle, and your plugin can compile against your changes too.

## Forks

To run a fork of Paper, Velocity, or Waterfall that's available from an endpoint implementing PaperMC's
[Fill API](https://fill.papermc.io/swagger-ui/index.html), register a downloads service for it, and a run task with the
platform's task type that uses it:

```kotlin
import xyz.jpenilla.runtask.service.DownloadsAPIService

val myForkDownloads = DownloadsAPIService.registerIfAbsent(project) {
  downloadsEndpoint = "https://downloads.example.com/v3/"
  downloadProjectName = "my-fork"
  // Optional, used in log messages. Defaults to a name derived from downloadProjectName.
  downloadProjectDisplayName = "My Fork"
}

tasks.register<xyz.jpenilla.runpaper.task.RunServer>("runMyFork") {
  downloadsApiService = myForkDownloads
  // Used in the "Starting ..." log message
  displayName = "My Fork"
  minecraftVersion("26.3")
  runDirectory(file("run-my-fork"))
  pluginJars(tasks.jar.flatMap { it.archiveFile })
}
```

Services are shared between projects by name, so registering the same project again returns the existing service.

If the fork isn't available from a compatible endpoint, run its jar with [`runJar(file)`](#your-own-server-jar). You
could technically implement `DownloadsAPIService` yourself for another kind of source, but this isn't a well-supported
path: the interface is designed around run-task's own services and may change between releases.

## Caches

Downloaded server and proxy jars, and downloaded plugins, are cached in
[Gradle's user home](https://docs.gradle.org/current/userguide/directory_layout.html#dir:gradle_user_home), at
`$GRADLE_USER_HOME/caches/run-task-jars`, where all your projects share them. To clear them:

| Task | Clears |
| ---- | ------ |
| `cleanPaperCache`, `cleanFoliaCache`, `cleanVelocityCache`, `cleanWaterfallCache` | Downloaded server and proxy jars |
| `cleanPaperPluginsCache`, `cleanVelocityPluginsCache`, `cleanWaterfallPluginsCache` | Downloaded plugins |
| `cleanCustomServiceCaches` | Jars from [fork endpoints](#forks) |
| `cleanAllRunTaskCaches` | Everything run-task has downloaded |

Each plugin adds the tasks for its platform, and `cleanFoliaCache` exists once `runFolia` is registered.

## Spigot

`RunServer` tasks can run any Bukkit-compatible server jar, like one you built with Spigot's BuildTools. Set the jar and
Minecraft version, and use legacy plugin loading, since only Paper supports loading plugins from outside the `plugins`
folder:

```kotlin
tasks.register<xyz.jpenilla.runpaper.task.RunServer>("runSpigot") {
  minecraftVersion("1.21.10")
  runJar(file("servers/spigot-1.21.10.jar"))
  legacyPluginLoading()
  pluginJars(tasks.jar.flatMap { it.archiveFile })
  runDirectory(file("run-spigot"))
}
```
