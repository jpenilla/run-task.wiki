Run Paper can also run [Folia](https://papermc.io/software/folia). To add a `runFolia` task:

```kotlin
runPaper.folia.registerTask()
```

`runFolia` uses the same Minecraft version as `runServer` unless you set one. To configure it, pass a block to
`registerTask`, or configure it later with `runPaper.folia.task { ... }`:

```kotlin
runPaper.folia.registerTask {
  minecraftVersion("26.3")
  downloadPlugins {
    hangar("squaremap", "1.4.4")
  }
}
```

## Plugin jars

`runPaper.folia.pluginsMode` controls which plugin jars `runFolia` loads. It doesn't affect `downloadPlugins`.

| Mode | Behavior |
| ---- | -------- |
| `PLUGIN_JAR_DETECTION` | Your plugin's jar is detected and added, like for `runServer`. This is the default. |
| `INHERIT_ALL` | Uses everything in `runServer`'s `pluginJars`, including the detected jar. |
| `INHERIT_NONE` | Starts with no plugin jars. |

```kotlin
runPaper.folia {
  pluginsMode = xyz.jpenilla.runpaper.RunPaperExtension.Folia.PluginsMode.INHERIT_ALL
}
```
