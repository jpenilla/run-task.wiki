Run tasks are regular [`JavaExec`](https://docs.gradle.org/current/dsl/org.gradle.api.tasks.JavaExec.html) tasks, so
options like `jvmArgs(...)`, `systemProperty(...)`, `environment(...)`, and `javaLauncher` work as usual. If your
project has a Java toolchain configured, run tasks use it by default.

## Additional options

On top of `JavaExec`'s own options, run tasks add these properties. The shorthand methods set them for you.

| Property | Type | Shorthand | Description |
| -------- | ---- | --------- | ----------- |
| `version` | `Property<String>` | `minecraftVersion(...)`, `velocityVersion(...)`, `waterfallVersion(...)` | The version to download and run. |
| `build` | `Property<Build>` | `build(number)` | The build to run. Defaults to the latest build for the version. |
| `runDirectory` | `DirectoryProperty` | `runDirectory(file)` | The directory to run in. Defaults to `run` in the project directory. Use this instead of `JavaExec`'s `workingDir`, which isn't a lazy property; run tasks set `workingDir` from `runDirectory` when they start. |
| `runClasspath` | `ConfigurableFileCollection` | `runJar(file)`, and `serverJar(file)` on `RunServer` | The server to run, instead of downloading one. A single jar is run with `java -jar`; with several, also set `mainClass`. |
| `pluginJars` | `ConfigurableFileCollection` | `pluginJars(...)` | Plugin jars to load. |
| `downloadPlugins` | `DownloadPluginsSpec` | `downloadPlugins { ... }` | Plugins to download and load, see [[Downloading Plugins|Downloading-Plugins]]. |

`runClasspath` and `pluginJars` are file collections, so they accept anything Gradle can resolve to files: files,
task outputs, configurations, and providers of any of these.

To download servers or plugins from other sources, or run other platforms like forks, see
[[Advanced Configuration|Advanced-Configuration]].

## Checking for new builds

When `build` is the latest build, run tasks check for a newer one at most once an hour. To change how often, set
`updateCheckFrequency` to a number and a unit (`d`, `h`, `m`, or `s`):

```properties
# gradle.properties
xyz.jpenilla.run-task.updateCheckFrequency=1d
```

- `--refresh-dependencies` checks right away.
- `--offline` uses the latest build already downloaded.

## Server settings

Program arguments go in `args(...)`, and JVM options and system properties in `jvmArgs(...)` and
`systemProperty(...)`. For example, to accept the EULA and override `server.properties` values:

```kotlin
tasks.runServer {
  systemProperty("com.mojang.eula.agree", true) // Paper accepts the EULA with this system property
  args("--port", "25566", "--online-mode", "false")
}
```

For other files, like plugin configs, write them before the server starts. For example, to turn off bStats on new run directories:

```kotlin
tasks.runServer {
  doFirst {
    val config = runDirectory.get().asFile.resolve("plugins/bStats/config.yml")
    if (!config.exists()) {
      config.parentFile.mkdirs()
      config.writeText("enabled: false\n")
    }
  }
}
```

## Java version

Run tasks use your project's Java toolchain by default. To run on a different Java version, for example a server that
needs a newer Java than you compile for, set the task's `javaLauncher`:

```kotlin
tasks.runServer {
  javaLauncher = javaToolchains.launcherFor {
    languageVersion = JavaLanguageVersion.of(25)
  }
}
```

## Run directories

Every run task runs in `run` in the project directory by default. That suits `runServer` and `runFolia`, which share a
directory on the assumption that you won't run them at the same time. If you apply more than one platform plugin to a
project, give each platform its own directory so their files don't mix, keeping `runServer` and `runFolia` together:

```kotlin
tasks {
  runServer {
    runDirectory(file("run-paper"))
  }
  runVelocity {
    runDirectory(file("run-velocity"))
  }
  runWaterfall {
    runDirectory(file("run-waterfall"))
  }
}

runPaper.folia.registerTask {
  runDirectory(file("run-paper"))
}
```

## Server and plugin jars

Plugin and server jars are ordinary Gradle file inputs, so they can come from your build, a dependency configuration,
or anywhere else Gradle can get files. For example, to load plugins from a Maven repository and run a server jar you
built yourself:

```kotlin
val extraPlugins = configurations.register("extraPlugins") {
  isTransitive = false
}

dependencies {
  "extraPlugins"("com.example:some-plugin:1.0.0")
}

tasks.runServer {
  pluginJars(extraPlugins)
  runJar(file("servers/paper-local.jar"))
}
```

### Plugins from other projects in your build

To load another project's plugin, such as a core plugin your plugin depends on, add a project dependency to a
configuration:

```kotlin
val localPlugins = configurations.register("localPlugins") {
  isTransitive = false
}

dependencies {
  "localPlugins"(project(":core"))
  // Or its shadow jar, if it uses Shadow:
  // "localPlugins"(project(":core", "shadowRuntimeElements"))
  // Or its reobfuscated jar, if it uses paperweight-userdev and the server is older than 1.20.5:
  // "localPlugins"(project(":core", "reobf"))
}

tasks.runServer {
  pluginJars(localPlugins)
}
```

Gradle builds the other project's jar before the run starts.

### Paper changes

If you're working on a change to Paper itself, such as a pull request, and want to try it with a plugin, it can make
more sense to publish a dev bundle from your Paper checkout to Maven Local and use it with paperweight-userdev. Then
`runDevBundleServer` runs your modified server, and your plugin can compile against your changes too (see
[Run Paper](#run-paper)).

## Your plugin's jar

The run tasks the plugins create add your plugin's jar to `pluginJars` automatically:

- The `shadowJar` output if your project has a `shadowJar` task, otherwise the `jar` output.
- With paperweight-userdev applied, `runServer` uses the `reobfJar` output for Minecraft versions older than 1.20.5,
  since those servers expect Spigot mappings. `runDevBundleServer` always uses the jar from before remapping.

This applies to `runServer`, `runVelocity`, `runWaterfall`, `runDevBundleServer`, and `runFolia` (see [[Folia]] for its
other modes), but not to run tasks you register yourself.

### Turning off plugin jar detection

Use the plugin's extension:

```kotlin
runPaper.disablePluginJarDetection()
runVelocityExtension.disablePluginJarDetection()
runWaterfallExtension.disablePluginJarDetection()
```

(The Velocity and Waterfall extensions have a suffix so they don't clash with the task names in the Kotlin DSL.)

## Registering more run tasks

You can register as many run tasks as you need with a platform's task type, such as `RunServer`, `RunVelocity`, or
`RunWaterfall`. Your plugin's jar isn't added to these automatically, so add it yourself:

```kotlin
tasks.register<xyz.jpenilla.runpaper.task.RunServer>("runOldServer") {
  minecraftVersion("1.21.11")
  runDirectory(file("run-old"))
  pluginJars(tasks.jar.flatMap { it.archiveFile })
}
```

## Run Paper

`RunServer` tasks have a few Paper-specific options:

| Option | Description |
| ------ | ----------- |
| `legacyPluginLoading` (`Property<Boolean>`), or `legacyPluginLoading()` | Copy plugin jars into the `plugins` folder instead of using Paper's `-add-plugin` option. Chosen automatically for Minecraft versions older than 1.16.5. |
| `ignoreUnsupportedJvm()` | Sets the `Paper.IgnoreJavaVersion` system property, so older Paper builds start on newer Java versions. Results vary. |
| `disablePluginRemapping()` | Sets the `paper.disablePluginRemapping` system property (1.20.5+). Faster first starts, but breaks plugins that use server internals with Spigot mappings. |

When [paperweight-userdev](https://github.com/PaperMC/paperweight) is applied, `runServer` uses the dev bundle's
Minecraft version by default, and a `runDevBundleServer` task runs the server from your dev bundle instead of a
downloaded one.

## Other tasks

Each plugin adds tasks to clear its download caches, for example `cleanPaperCache` and `cleanPaperPluginsCache` (and
the Velocity, Waterfall, and Folia equivalents). `cleanAllRunTaskCaches` clears everything run-task has downloaded.

## Defaults

Run tasks set some system properties by default. They're set like any you'd add yourself, so you can override or
remove them.

| System property | Set by | Why |
| --------------- | ------ | --- |
| `xyz.jpenilla.run-task=true` | All run tasks | Lets a plugin tell when it's running in a run task. |
| `net.kyori.adventure.text.warnWhenLegacyFormattingDetected=true` | All run tasks | Makes [Adventure](https://docs.advntr.dev) warn when text components contain legacy formatting codes. |
| `file.encoding=UTF-8` | All run tasks | Prevents garbled console output on systems whose locale isn't UTF-8. |
| `disable.watchdog=true` | `RunServer` tasks | Stops the watchdog from killing the server while it's paused in a debugger. |

```kotlin
tasks.runServer {
  // Override a default
  systemProperty("disable.watchdog", false)
  // Remove a default
  systemProperties.remove("net.kyori.adventure.text.warnWhenLegacyFormattingDetected")
}
```

## Fixed arguments

`RunServer` tasks always pass `--nogui` (Minecraft 1.15+), so the server's GUI window doesn't open. There's currently
no option to turn this off, but one could be added if there's demand.
