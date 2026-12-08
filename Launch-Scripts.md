> [!NOTE]
> Launch scripts are in development and not in a release yet. See [#167](https://github.com/jpenilla/run-task/pull/167).

Running a server through a Gradle task works, but Gradle sits between your terminal and the server: its output mixes
with the server's, the server's console doesn't get a real terminal (so no tab completion or command history), and
stopping Gradle doesn't always stop the server cleanly.

A launch script fixes this. It uses Gradle to bring everything up to date (your plugin jar, the server jar, downloaded
plugins, etc.), then starts the server directly with `exec`, configured exactly as the run task would have run it.
Console input goes straight to the server, its output isn't passed through Gradle, and signals and exit codes behave
as expected.

## Generating a script

Generate a script for any run task, with no build script changes needed:

```shell
./gradlew generateLaunchScript --task=runServer
```

This writes a POSIX sh script named `runServer.sh` to the project directory. It contains no machine-specific paths, so
you can commit it.

| Option | Description |
| ------ | ----------- |
| `--task=<task>` | The run task to generate a script for (required). A task name, or a task path in the same project. |
| `--name=<name>` | The script's file name. Defaults to `<task>.sh`. |
| `--dir=<dir>` | Where to write the script, relative to the project directory. Defaults to the project directory. |

In multi-project builds, run the `generateLaunchScript` task of the project that owns the run task, for example
`./gradlew :my-plugin:generateLaunchScript --task=runServer`.

Scripts run Gradle through the [Gradle wrapper](https://docs.gradle.org/current/userguide/gradle_wrapper.html), so the
build needs `gradlew` in its root directory.

## Using a script

```shell
./runServer.sh                      # build with Gradle, then run the server
./runServer.sh -- --port 25566      # arguments after -- go to the server
./runServer.sh --no-build           # skip Gradle and reuse the last prepared launch
./runServer.sh --prepare            # only build and prepare, then exit
./runServer.sh --help               # list all options
```

Each place the script starts something has its own way to pass it extra arguments:

| To pass | Use | Example |
| ------- | --- | ------- |
| Arguments to the server | `--` | `./runServer.sh -- --port 25566` |
| JVM options to the server | `RUN_TASK_JVM_ARGS` | `RUN_TASK_JVM_ARGS=-Xmx4G ./runServer.sh` |
| Arguments to Gradle | `RUN_TASK_GRADLE_ARGS` | `RUN_TASK_GRADLE_ARGS=--offline ./runServer.sh` |

Both variables are split like a shell command line, so quote values that contain spaces; nothing in them is
expanded. Options in `RUN_TASK_JVM_ARGS` go after the run task's own JVM arguments, so they override them; for example,
`-Xmx4G` replaces a heap size the build sets.

For Gradle's own JVM options, pass `-Dorg.gradle.jvmargs=...` in `RUN_TASK_GRADLE_ARGS`, quoted if it has several:
`RUN_TASK_GRADLE_ARGS='"-Dorg.gradle.jvmargs=-Xmx2G -XX:+UseG1GC"'`.

Gradle's build output is shown before the server starts. To hide it, pass `--quiet` in `RUN_TASK_GRADLE_ARGS`.

The exit code is Gradle's if the build fails, `2` for invalid usage, `1` if the script can't launch (for example,
missing launch files or a debugger conflict), and the server's own exit code otherwise.

## Debugging and JVM options

The script can start the server with a debugger agent, in any of the JVM's connection modes. Each option accepts an
address as a port or `HOST:PORT`, and defaults to `localhost:5005`.

| Option | The server... | Use it to |
| ------ | ------------- | --------- |
| `--debug` | listens for a debugger and starts right away | attach whenever you want |
| `--debug-wait` | listens for a debugger and waits for it before starting | debug startup, like plugin loading |
| `--debug-connect` | connects to a debugger that's already listening, and waits for it to resume | keep a debugger listening while you restart the server, or debug a server that can't accept connections, like one in a container |

```shell
./runServer.sh --debug              # debugger on localhost:5005
./runServer.sh --debug=5006         # debugger on localhost:5006
./runServer.sh --debug-wait         # wait for a debugger before starting
./runServer.sh --debug-connect      # connect to a debugger listening on localhost:5005
```

To attach, use your IDE's remote debugging, such as IntelliJ IDEA's **Remote JVM Debug** run configuration: in
**Attach** mode for `--debug` and `--debug-wait`, or **Listen** mode for `--debug-connect` (turn on auto restart to keep
it listening between runs). Hot-swap works over the attached debugger too (see [[Debugging]]).

If the run task already configures a debugger agent, through its `jvmArgs` or Gradle's `--debug-jvm`, or one is set in
`RUN_TASK_JVM_ARGS`, `JAVA_TOOL_OPTIONS` or `JDK_JAVA_OPTIONS`, the script stops with an error instead of starting a
second one.

Other JVM options go in `RUN_TASK_JVM_ARGS`. For example, to record a
[Java Flight Recorder](https://docs.oracle.com/en/java/javase/25/jfapi/) profile you can open in IntelliJ IDEA:

```shell
RUN_TASK_JVM_ARGS='-XX:StartFlightRecording=filename=server.jfr' ./runServer.sh
```

The recording is written to the run directory. IntelliJ IDEA's profiler can also attach to the running server directly.

## Windows

Run the script from Git Bash. For a fully interactive console (tab completion, command history), use Git Bash inside
Windows Terminal; Git Bash's default window (mintty) doesn't give programs like Java a real console.

On Windows, the server needs Java 9 or newer; with Java 8, preparing the launch fails with an error.

Git Bash rewrites arguments that look like POSIX paths, such as `-Dfoo=/bar`, into Windows paths. If that mangles a
value in `RUN_TASK_JVM_ARGS` or after `--`, run the script with `MSYS_NO_PATHCONV=1`.

In `RUN_TASK_JVM_ARGS` and `RUN_TASK_GRADLE_ARGS`, a backslash outside quotes escapes the next character, as on a shell
command line. Quote Windows paths, or use forward slashes: `RUN_TASK_JVM_ARGS='"-Dfoo=C:\path"'`.

## Committing the script

Consider adding the script to `.gitattributes` so it keeps LF line endings on every OS:

```gitattributes
/runServer.sh text eol=lf
```

If you generated it on Windows, mark it as executable so it runs on Linux and macOS:

```shell
git update-index --chmod=+x runServer.sh
```

The script depends only on a small launch format, which rarely changes. If a run-task update changes it, the script
tells you to regenerate it.

The script finds your build through paths relative to its own location, which is what lets it work in any checkout. If
you move it, regenerate it with `--dir` instead.

## doFirst and doLast

The script runs the run task through Gradle to prepare the launch, so the task's actions run then, before the server
starts:

| Action | Through Gradle | Through the script | With `--no-build` |
| ------ | -------------- | ------------------ | ----------------- |
| `doFirst { }` | Before the server starts | Before the server starts | Doesn't run |
| `doLast { }` | After the server stops | **Before the server starts** | Doesn't run |

So `doFirst` works for preparing files, like the bStats example in
[[Run Tasks|Run-Tasks#preparing-files]], but `doLast` can't react to the server stopping. To do
something after the server stops, run it after the script exits instead.

## AI coding agents

When an AI coding agent runs a run task through Gradle, the task logs a note pointing it to launch scripts. Agents are
detected through the `AI_AGENT` environment variable or a vendor-specific one such as `CLAUDECODE`, `CODEX_THREAD_ID`,
`GEMINI_CLI`, or `CURSOR_AGENT`. To change what happens, set the `xyz.jpenilla.run-task.agentGradleRun`
[Gradle property](https://docs.gradle.org/current/userguide/build_environment.html#sec:project_properties):

| Value | When an agent runs a run task through Gradle |
| ----- | -------------------------------------------- |
| `note` | The task logs a note pointing to launch scripts. This is the default. |
| `allow` | The task runs as usual, without the note. |
| `deny` | The task fails with a message pointing to launch scripts. |

```properties
# gradle.properties
xyz.jpenilla.run-task.agentGradleRun=deny
```

Launch scripts work either way.

## How it works

When the script runs Gradle, the run task does all of its usual preparation, then writes the launch files to
`build/run-task/launch/<task>/` instead of starting the server:

| File | Contents |
| ---- | -------- |
| `launch.sh` | The launcher the script runs. It changes to the run directory, applies the run task's environment changes, and `exec`s the run task's Java. |
| `jvm.args` | The run task's JVM arguments, as a [Java argument file](https://docs.oracle.com/en/java/javase/21/docs/specs/man/java.html#java-command-line-argument-files). |
| `main.args` | The jar or classpath and main class, then the server arguments, as a Java argument file. |
| `format` | The launch format version, written last. The script checks it matches its own, and asks you to regenerate the script if not. |

On Windows, the launcher passes Java's arguments through the argument files, with `RUN_TASK_JVM_ARGS` between them.

These files are machine-specific and are rewritten on every run, so don't commit them.

The server runs on the same Java as the run task: its `javaLauncher`, which is your project's Java toolchain if one is
configured, otherwise the Java that Gradle runs on (see [[Run Tasks|Run-Tasks#java-version]]). Gradle resolves it when
it prepares the launch, downloading it if toolchain auto-provisioning is set up, and the launch files point to it.

Environment changes made by the run task (for example `environment("FOO", "bar")` or `environment.remove("FOO")`)
are applied on top of the environment the script is started from.
