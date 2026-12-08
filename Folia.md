Run Paper can also run [Folia](https://papermc.io/software/folia). To add a `runFolia` task:

```kotlin
runPaper.folia.registerTask()
```

To configure it, pass a block to `registerTask`, or configure it later with `runPaper.folia.task { ... }`:

```kotlin
runPaper.folia.registerTask {
  minecraftVersion("26.3")
  downloadPlugins {
    hangar("squaremap", "1.4.4")
  }
}
```

## What runFolia shares with runServer

`runFolia` is its own `RunServer` task, so everything on [[Run Tasks|Run-Tasks]], including the Paper options, applies
to it. Only its Minecraft version comes from `runServer`; configure everything else on `runFolia` itself:

| | `runFolia` |
| - | ---------- |
| Minecraft version | Same as `runServer` unless you set one. Folia doesn't release for every version Paper does, so set it if Folia doesn't have `runServer`'s version. |
| Run directory | `run`, the same default as `runServer`, so they share it. If you change `runServer`'s, `runFolia` doesn't follow; set it on both (see [[Run Tasks|Run-Tasks#run-directories]]). |
| Plugin jars | Your plugin's jar is detected and added. See [below](#plugin-jars) to inherit `runServer`'s instead. |
| `downloadPlugins`, `args`, `jvmArgs` | Not shared. Use a [[shared download spec|Plugins#sharing-downloads-between-tasks]] to download the same plugins. |
| Server jars | Downloaded from Folia's own builds, and cleared with `cleanFoliaCache`. |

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
