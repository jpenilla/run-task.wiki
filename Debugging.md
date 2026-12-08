## IntelliJ IDEA

IntelliJ IDEA can debug Gradle tasks out of the box: run a run task in debug mode from the Gradle tool window
(or a run configuration), and the debugger attaches to the server's JVM automatically. Since IntelliJ IDEA 2024.3,
you can profile run tasks the same way.

## Other IDEs and launch scripts

Gradle's `--debug-jvm` option starts a run task with a debugger listening on port 5005, waiting for you to attach with
your IDE's remote debugging:

```shell
./gradlew runServer --debug-jvm
```

[[Launch scripts|Launch-Scripts#debugging-and-jvm-options]] have `--debug-wait` for the same, plus `--debug`
(doesn't wait) and `--debug-connect` (connects to a listening debugger).

## Hot-swap

Most JVMs support basic hot-swap, like changing method bodies, out of the box. The JetBrains Runtime goes further and
allows changes like adding and removing methods. To run your run tasks on it, add a toolchain resolver and set the
tasks' Java launcher:

`settings.gradle.kts`
```kotlin
plugins {
  // add toolchain resolver
  id("org.gradle.toolchains.foojay-resolver-convention") version "1.0.0"
}
```

`build.gradle.kts`
```kotlin
tasks.withType(xyz.jpenilla.runtask.task.AbstractRun::class) {
  javaLauncher = javaToolchains.launcherFor { 
    vendor = JvmVendorSpec.JETBRAINS
    languageVersion = JavaLanguageVersion.of(25)
  }
  jvmArgs("-XX:+AllowEnhancedClassRedefinition")
}
```

If you use Shadow to relocate dependencies, hot-swap may need a jar without relocations, either by disabling them or
by running a separate unrelocated jar.
