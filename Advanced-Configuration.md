Most projects only need [[Configuring Run Tasks|Configuring-Run-Tasks]]. This page covers changing where servers and
plugins are downloaded from, for example to run software that isn't supported out of the box.

## Downloading servers from another endpoint

Run tasks download servers through a downloads API service. The built-in ones use PaperMC's
[Fill API](https://fill.papermc.io/swagger-ui/index.html). To download a project from another endpoint that implements
the same API, register a service for it and set it on a run task:

```kotlin
import xyz.jpenilla.runtask.service.DownloadsAPIService

val myForkDownloads = DownloadsAPIService.registerIfAbsent(project) {
  downloadsEndpoint = "https://downloads.example.com/v3/"
  downloadProjectName = "my-fork"
  // Optional, used in log messages. Defaults to a name derived from downloadProjectName.
  downloadProjectDisplayName = "My Fork"
}

tasks.runServer {
  downloadsApiService = myForkDownloads
}
```

Services are shared between projects by name, so registering the same project again returns the existing service.
Their downloads are cached in Gradle's user home, and `cleanCustomServiceCaches` clears them.

For a source that doesn't implement the Fill API, you could technically implement `DownloadsAPIService` yourself and set
it as a task's `downloadsApiService`. This isn't a well-supported path, though: the interface is designed around
run-task's own services and may change between releases. Running a jar you get some other way, with `runJar(file)` or
`runClasspath`, is usually simpler.

## Running other platforms, like forks

To run software that loads plugins the same way as Paper, Velocity, or Waterfall, such as a fork, register a run task
with that platform's task type and point it at the right downloads:

```kotlin
tasks.register<xyz.jpenilla.runpaper.task.RunServer>("runMyFork") {
  downloadsApiService = myForkDownloads
  // Used in the "Starting ..." log message
  displayName = "My Fork"
  minecraftVersion("26.3")
  runDirectory(file("run-my-fork"))
  pluginJars(tasks.jar.flatMap { it.archiveFile })
}
```

If the software isn't available from a compatible endpoint, run your own jar with `runJar(file)` or `runClasspath`
instead (see [[Configuring Run Tasks|Configuring-Run-Tasks#server-and-plugin-jars]]).

## Downloading plugins from other instances

The built-in `hangar` and `modrinth` sources use the public Hangar and Modrinth APIs. To download from another instance,
add another source with its own URL:

```kotlin
import xyz.jpenilla.runtask.pluginsapi.hangar.HangarApi

tasks.runServer {
  downloadPlugins {
    register<HangarApi>("myHangar") {
      url = "https://hangar.example.com"
      add("MyPlugin", "1.0.0")
    }
  }
}
```

`ModrinthApi` works the same way. Hangar sources download the jar for the run task's platform (see
[[Downloading Plugins|Downloading-Plugins]]).

## Running Spigot

`RunServer` tasks can run any Bukkit-compatible server jar, like one you built with Spigot's BuildTools. Set the jar and
Minecraft version, and use legacy plugin loading, since only Paper supports loading plugins from outside the `plugins`
folder:

```kotlin
val runSpigot by tasks.registering(RunServer::class) {
  minecraftVersion("1.21.10")
  runJar(file("servers/spigot-1.21.10.jar"))
  legacyPluginLoading()
  pluginJars(tasks.jar.flatMap { it.archiveFile })
  runDirectory = layout.projectDirectory.dir("run-spigot")
}
```
