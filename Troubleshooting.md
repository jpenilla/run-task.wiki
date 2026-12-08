## Unknown Paper version

```
> Unknown Paper Version (failed to fetch or find in local cache): 26.1.1
```

- Check that the version exists, and is spelled the way the downloads API lists it.
- Update run-task. Older releases can't find newer versions; for example, Minecraft 26.x needs run-task 3.
- With `--offline`, only versions you've already downloaded are available.

## Cannot set the value of property 'downloadsApiService'

```
> Could not create task ':my-plugin:runServer'.
   > Could not create task of type 'RunServer'.
      > Cannot set the value of property 'downloadsApiService' of type xyz.jpenilla.runtask.service.DownloadsAPIService using a provider of type xyz.jpenilla.runtask.service.DownloadsAPIServiceImpl.
```

This happens in multi-project builds where several projects apply run-task plugins with their own versions, and the
projects apply different sets of plugins. Declare the run-task plugins once in the root project instead, as described
in [[Multi-project builds|Getting-Started#multi-project-builds]].
