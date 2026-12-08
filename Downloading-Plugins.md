Run tasks can download plugins to load alongside yours, from [Modrinth](https://modrinth.com),
[Hangar](https://hangar.papermc.io), GitHub Releases, or a URL. Downloads are cached in Gradle's user home and shared
between all your projects.

The examples use Run Paper's `runServer` task and `runPaper` extension, but downloads work the same way on every
platform. Each source needs to give the jar for the platform you're running:

- **Hangar** picks the platform automatically, so the same line works for Paper, Velocity, and Waterfall, as long as
  the project supports them.
- **Modrinth** usually has a separate version for each platform. Use the ID of the version for your platform: a
  version number is often shared by several platforms, and Modrinth then returns just one of them.
- **GitHub Releases** and **URLs** download exactly the file you name.

## Adding downloads to a task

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

## Sharing downloads between tasks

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

## Other sources

For plugins from anywhere else, like a Maven repository or another task in your build, add the files with
`pluginJars` (see [[Configuring Run Tasks|Configuring-Run-Tasks]]).
