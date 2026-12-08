[![latest release](https://img.shields.io/gradle-plugin-portal/v/xyz.jpenilla.run-paper?label=latest%20release)](https://plugins.gradle.org/search?term=xyz.jpenilla.run-)

Apply the plugin for the platform you want to run in `build.gradle.kts`, replacing `VERSION` with the latest release,
and set the version of the server or proxy to run. Your plugin's jar is added to the run automatically.

## Paper

```kotlin
plugins {
  id("xyz.jpenilla.run-paper") version "VERSION"
}

tasks.runServer {
  minecraftVersion("26.3")
}
```

Start the server with `./gradlew runServer`.

Run Paper can also run [Folia](https://papermc.io/software/folia), Paper's multithreaded fork. To add a `runFolia`
task, which runs the same Minecraft version as `runServer`:

```kotlin
runPaper.folia.registerTask()
```

Start it with `./gradlew runFolia`. See [[Folia]] for more options.

## Velocity

```kotlin
plugins {
  id("xyz.jpenilla.run-velocity") version "VERSION"
}

tasks.runVelocity {
  velocityVersion("4.3.1")
}
```

Start the proxy with `./gradlew runVelocity`.

## Waterfall

```kotlin
plugins {
  id("xyz.jpenilla.run-waterfall") version "VERSION"
}

tasks.runWaterfall {
  waterfallVersion("1.21")
}
```

Start the proxy with `./gradlew runWaterfall`.

## Multi-project builds

If more than one project in your build applies run-task plugins, declare the plugins with their versions once in the
root project, with `apply false`, and apply them in subprojects without a version:

```kotlin
// build.gradle.kts in the root project
plugins {
  id("xyz.jpenilla.run-paper") version "VERSION" apply false
}
```

```kotlin
// build.gradle.kts in a subproject
plugins {
  id("xyz.jpenilla.run-paper")
}
```

The plugins share build services between projects, and a [Gradle bug](https://github.com/gradle/gradle/issues/17559)
causes errors when projects load them separately and apply different sets of plugins (see [[Troubleshooting]]). Adding
the plugins as dependencies of your build logic, such as `buildSrc` or a convention plugin, works too.

## Next steps

- [[Configuring Run Tasks|Configuring-Run-Tasks]]: change how runs are set up, and add more run tasks
- [[Downloading Plugins|Downloading-Plugins]]: add other plugins to your runs
- [[Launch Scripts|Launch-Scripts]]: run servers without Gradle in between
