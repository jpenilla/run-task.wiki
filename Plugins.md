Runs load your plugin's jar automatically. You can add other plugins by downloading them, or from Maven, other projects
in your build, and local files.

## Your plugin's jar

The run tasks the plugins create add your plugin's jar to `pluginJars` automatically:

- The `shadowJar` output if your project has a `shadowJar` task, otherwise the `jar` output.
- With paperweight-userdev applied, `runServer` uses the `reobfJar` output for Minecraft versions older than 1.20.5,
  since those servers expect Spigot mappings. `runDevBundleServer` always uses the jar from before remapping.

This applies to `runServer`, `runVelocity`, `runWaterfall`, `runDevBundleServer`, and `runFolia` (see [[Folia]] for its
other modes), but not to run tasks you register yourself.

### Turning off detection

Use the plugin's extension:

```kotlin
runPaper.disablePluginJarDetection()
runVelocityExtension.disablePluginJarDetection()
runWaterfallExtension.disablePluginJarDetection()
```

(The Velocity and Waterfall extensions have a suffix so they don't clash with the task names in the Kotlin DSL.)

## Downloading plugins

Run tasks can download plugins from [Modrinth](https://modrinth.com), [Hangar](https://hangar.papermc.io), GitHub
Releases, or a URL. Downloads are cached and shared between all your projects (see [[Servers|Servers#caches]]).

```kotlin
tasks.runServer {
  downloadPlugins {
    // Project and version ID (shown on the Modrinth version page)
    modrinth("luckperms", "b0mk8uS6")
    // Project and version
    hangar("squaremap", "1.4.4")
    // Owner, repository, release tag, and asset file name
    github("Hexaoxide", "Carbon", "v3.0.0-beta.39", "carbonchat-paper-3.0.0-beta.39.jar")
    // Any URL whose content won't change
    url("https://example.com/MyPlugin.jar")
  }
}
```

Downloads work the same way for every platform's run tasks. Each source needs to give the jar for the platform you're
running:

- **Hangar** picks the platform automatically, so the same line works for Paper, Velocity, and Waterfall, as long as
  the project supports them.
- **Modrinth** usually has a separate version for each platform. Use the ID of the version for your platform: a
  version number is often shared by several platforms, and Modrinth then returns just one of them.
- **GitHub Releases** and **URLs** download exactly the file you name.

### Sharing downloads between tasks

Create download specs with `downloadPluginsSpec`, combine them with `from`, and add them to run tasks:

```kotlin
val commonPlugins = runPaper.downloadPluginsSpec {
  hangar("squaremap", "1.4.4")
}

val allPlugins = runPaper.downloadPluginsSpec {
  from(commonPlugins)
  modrinth("luckperms", "b0mk8uS6")
}

tasks.runServer {
  downloadPlugins.from(allPlugins)
}
```

### Other Hangar and Modrinth instances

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

`ModrinthApi` works the same way.

## Plugins from Maven and files

`pluginJars` is a file collection, so it accepts anything Gradle can resolve to files: files, task outputs,
configurations, and providers of any of these. For example, to load a plugin from a Maven repository and a local jar:

```kotlin
val extraPlugins = configurations.register("extraPlugins") {
  isTransitive = false
}

dependencies {
  "extraPlugins"("com.example:some-plugin:1.0.0")
}

tasks.runServer {
  pluginJars(extraPlugins)
  pluginJars(file("libs/SomePlugin.jar"))
}
```

## Plugins from other projects in your build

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
