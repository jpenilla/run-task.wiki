Run tasks are regular [`JavaExec`](https://docs.gradle.org/current/dsl/org.gradle.api.tasks.JavaExec.html) tasks, so
options like `jvmArgs(...)`, `systemProperty(...)`, `environment(...)`, and `javaLauncher` work as usual.

## Additional options

On top of `JavaExec`'s own options, run tasks add these properties. The shorthand methods set them for you.

| Property | Shorthand | Description |
| -------- | --------- | ----------- |
| `version` | `minecraftVersion(...)`, `velocityVersion(...)`, `waterfallVersion(...)` | The version to run, see [[Servers]]. |
| `build` | `build(number)` | The build to run. Defaults to the latest, see [[Servers]]. |
| `runClasspath` | `runJar(file)`, and `serverJar(file)` on `RunServer` | A server to run instead of downloading one, see [[Servers|Servers#your-own-server-jar]]. |
| `pluginJars` | `pluginJars(...)` | Plugin jars to load, see [[Plugins]]. |
| `downloadPlugins` | `downloadPlugins { ... }` | Plugins to download and load, see [[Plugins|Plugins#downloading-plugins]]. |
| `runDirectory` | `runDirectory(file)` | The directory to run in. Defaults to `run` in the project directory. Use this instead of `JavaExec`'s `workingDir`, which isn't a lazy property. |

### Paper options

`RunServer` tasks have a few Paper-specific options:

| Option | Description |
| ------ | ----------- |
| `legacyPluginLoading` (`Property<Boolean>`), or `legacyPluginLoading()` | Copy plugin jars into the `plugins` folder instead of using Paper's `-add-plugin` option. Chosen automatically for Minecraft versions older than 1.16.5. |
| `ignoreUnsupportedJvm()` | Sets [`Paper.IgnoreJavaVersion`](https://docs.papermc.io/paper/reference/system-properties/#paperignorejavaversion), so older Paper builds start on newer Java versions. Results vary. |
| `disablePluginRemapping()` | Sets the `paper.disablePluginRemapping` system property (1.20.5+). Faster first starts, but breaks plugins that use server internals with Spigot mappings. |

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

### Preparing files

To change files in the run directory before the server starts, such as settings that have no command-line option, use
`doFirst`. This works on every platform, including for Velocity's
`velocity.toml` and Waterfall's `config.yml`. To set Paper's MOTD on every run:

```kotlin
import java.util.Properties

tasks.runServer {
  val motd = "Testing ${project.name}"
  doFirst {
    val file = runDirectory.get().asFile.resolve("server.properties")
    val properties = Properties()
    if (file.exists()) file.reader().use { properties.load(it) }
    properties["motd"] = motd
    file.writer().use { properties.store(it, null) }
  }
}
```

The `import` goes at the top of your build script. To create a file only when it's missing, so your own changes stick,
like turning off bStats in new Paper run directories:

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

With a launch script, `doFirst` runs when the script prepares the launch, not with `--no-build` (see [[Launch
Scripts|Launch-Scripts#dofirst-and-dolast]]).

## Java version

Run tasks use your project's Java toolchain if one is configured, otherwise the Java that Gradle runs on. To run on a
different Java version, for example a server that needs a newer Java than you compile for, set the task's
`javaLauncher`:

```kotlin
tasks.runServer {
  javaLauncher = javaToolchains.launcherFor {
    languageVersion = JavaLanguageVersion.of(25)
  }
}
```

## Arguments and system properties

Arguments and system properties set on the run task apply to every run. For a single run, a
[[launch script|Launch-Scripts]] can pass them instead.

### Server and proxy options

**Paper** takes settings like the port and online mode as command-line options, which override `server.properties`:

```kotlin
tasks.runServer {
  args("--port", "25566", "--online-mode", "false")
}
```

See Paper's [CLI arguments](https://docs.papermc.io/paper/reference/cli-arguments/) for all of them.

**Velocity** takes a port, and servers to connect to, which is handy for pointing it at a local backend:

```kotlin
tasks.runVelocity {
  args("--port", "25577", "--add-server", "local:127.0.0.1:25566", "--ignore-config-servers")
}
```

Run Velocity's jar with `--help` to list its options. Waterfall doesn't take settings as options; use its
[`config.yml`](https://docs.papermc.io/waterfall/configuration/) (see [Preparing files](#preparing-files)).

### System properties

System properties are JVM options, so they go in `systemProperty(...)` or `jvmArgs("-D...")`, not `args(...)`. For
example, to accept the EULA on Paper:

```kotlin
tasks.runServer {
  systemProperty("com.mojang.eula.agree", true)
}
```

See the [Paper](https://docs.papermc.io/paper/reference/system-properties/) and
[Velocity](https://docs.papermc.io/velocity/reference/system-properties/) docs for the system properties they support.

## Defaults

Run tasks set some system properties by default. They're set like any you'd add yourself, so you can override or remove
them.

| System property | Set by | Why |
| --------------- | ------ | --- |
| `xyz.jpenilla.run-task=true` | All run tasks | Lets a plugin tell when it's running in a run task. |
| [`net.kyori.adventure.text.warnWhenLegacyFormattingDetected=true`](https://docs.papermc.io/paper/reference/system-properties/#netkyoriadventuretextwarnwhenlegacyformattingdetected) | All run tasks | Makes [Adventure](https://docs.advntr.dev) warn when text components contain legacy formatting codes. |
| `file.encoding=UTF-8` | All run tasks | Prevents garbled console output on systems whose locale isn't UTF-8. |
| [`disable.watchdog=true`](https://docs.papermc.io/paper/reference/system-properties/#disablewatchdog) | `RunServer` tasks | Stops the watchdog from killing the server while it's paused in a debugger. |

```kotlin
tasks.runServer {
  // Override a default
  systemProperty("disable.watchdog", false)
  // Remove a default
  systemProperties.remove("net.kyori.adventure.text.warnWhenLegacyFormattingDetected")
}
```

Paper's `RunServer` tasks always pass `--nogui` (Minecraft 1.15+), so the server's GUI window doesn't open. There's
currently no option to turn this off, but one could be added if there's demand.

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

To run forks or Spigot with their own tasks, see [[Servers]].
