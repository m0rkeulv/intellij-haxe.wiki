This page explains how to build Haxe code from the IDE, run what you built, and add commands of your own. Everything
starts from the **Haxe** tool window (see [The Haxe Tool Window](The-Haxe-Tool-Window)). The fields of each run
configuration are described in [Run Configurations](Run-Configurations); debugging is covered in
[Debugging Overview](Debugging-Overview).

## Ways to build and run

| You want to | Use | Output appears in |
|---|---|---|
| Run one of a build file's actions (build, test, run, clean or your own) | Double-click the action in the build file's **Actions** group | **Run** tool window |
| Build the program and launch it, or debug it | The **Build & run** row in the **Actions** group | **Build** tool window for the compile, then **Run** or **Debug** |
| Build modules with the IDE's own build actions | The module's **Build command** and **Build \| Build Project** | **Run** tool window, **Haxe Build** tab |
| Compile before any run configuration starts | The **Run Haxe action** before-launch step | **Build** tool window |
| Run a single haxe command | **Execute Haxe Command** in the tool window toolbar | **Run** tool window |

Before any of these runs, the IDE saves all open files. A build runs code from the project, such as macros and build
scripts, so in a project that is not trusted you are asked to trust it first. See
[Core Concepts](Core-Concepts#project-trust).

## Build file actions

Every build file in the **Haxe** tool window has an **Actions** group. It holds the built-in actions of the build
file's type, your [custom actions](#custom-actions) and, when the plugin can launch the output, a
[**Build & run**](#build--run) row.

| Build file | Built-in actions | Command they run |
|---|---|---|
| hxml | **Build** | `haxe <file>` |
| Lime or OpenFL project (xml, or a Lime `.hxp` project) | **test**, **run**, **build**, **clean** | `haxelib run lime <action> <file> <target>` (`openfl` instead of `lime` for an OpenFL project) |
| NME project (`.nmml`) | **test**, **run**, **build**, **clean** | `haxelib run nme <action> <file> <target>` |
| HXP script | **build** | `haxelib run hxp <file>` |

- `<target>` is the target currently selected for the file. Change it on the file's **Target** row; see
  [Targets and Sections](Targets-and-Sections).
- `haxe` comes from the module's Haxe SDK. For `haxelib`, see
  [Which haxelib the plugin uses](Libraries-and-Haxelib#which-haxelib-the-plugin-uses).
- An hxml file's commands run in its working directory, which you can change with **Set Working Directory…** (see
  [Build Files](Build-Files#working-directory-of-an-hxml-file)). The commands of other build files run in the build
  file's folder.
- For the Lime `air` target, the plugin passes the Flex/AIR SDK set for the project to the Lime tool as `AIR_SDK`.

To run an action, double-click it, or select it and press **Enter**, or right-click it and choose **Run**.

The first time you run an action, the plugin creates a **Haxe Action** run configuration for it, named after the file
and the action (for example `build.hxml Build`). Later runs reuse it. The configuration is selected in the run
widget, so you can run it again from the main toolbar. It stores the file and the action name, not the command line,
so a changed target or SDK applies the next time it runs.

## Build & run

The **Build & run** row builds the file and then launches the program it produces. Next to the row's name you see
which kind of run configuration it uses, for example HashLink Application. The row appears only when the plugin knows
where the build's output goes and has a run configuration that can launch it:

| Build output | Run configuration |
|---|---|
| HashLink bytecode (`-hl out.hl`, or the Lime `hl` target) | **HashLink Application** |
| JavaScript (`-js out.js`, or the Lime `html5` target) | **Haxe Web Browser** |
| SWF (`-swf out.swf`, or the Lime or NME `flash` target) | **Haxe Flash Application** |
| The Lime `air` target | **Haxe AIR Application** |
| A C++ executable from a Lime, OpenFL or NME project | **HXCPP Application (IntelliJ)** |
| Neko (`-neko out.n`, or the Lime or NME `neko` target) | **Neko Application** |

There is no **Build & run** row for other outputs, for example a C++ build from a plain hxml file, Lime builds for
macOS, Android or iOS, or a plain HXP script. For those, run the build file's own **run** or **test** action, or create
a run configuration yourself.

To use it:

- **Run**: double-click the row, or right-click it and choose **Run**.
- **Debug**: right-click the row and choose **Debug**. This is offered for HashLink, C++, JavaScript and SWF output.
  Debugging SWF output (Flash and AIR) needs the Flash/Flex plugin, which is available for IntelliJ IDEA Ultimate only.
  See [Debugging Overview](Debugging-Overview).
- **Profile** (Experimental): right-click the row and choose **Profile** (shown as **Profile with '*profiler*'** when
  only one profiler fits). This needs IntelliJ IDEA Ultimate and is offered for HashLink, C++, JavaScript and AIR
  output; see [Profiling Overview](Profiling-Overview).

The first launch creates a run configuration named after the file and the kind, for example
`build.hxml (HashLink)`. It has a [**Run Haxe action**](#the-run-haxe-action-before-launch-step) step that runs the
file's default build action before the program starts, and the plugin fills in where the output is. Later launches
reuse the configuration and update the output paths if the build's layout changed; your other settings stay. Some
values cannot be guessed, such as the browser, the Flash player or the Flex/AIR SDK. If one is missing, complete it in
the run configuration; see [Run Configurations](Run-Configurations).

When you choose **Debug**, the compile gets the arguments that make the output debuggable, for example `-debug`, and
for C++ the debug server library. See [Debugging HXCPP](Debugging-HXCPP).

## The build command

Each module in the **Haxe** tool window has a **Compilation** group. Its **Build command** row says what the IDE runs
when you build the module with **Build | Build Project** or **Build | Build Module**. A module without a build command
is not built by these actions. Projects created from a new-project wizard template that generates a build file, and
modules converted from 1.x, get a build command right away; otherwise it is **(not set)** until you choose one.

To set the build command:

1. Click the **Build command** row, or right-click it and choose **Configure Build Command…**.
2. In the **Build Command** dialog, set the fields:

   | Field | Meaning |
   |---|---|
   | **Build file:** | The build file to build. **None (skip on project build)** removes the build command. |
   | **Command:** | **(default)** runs the file's default build action. Pick another action of the file to run that instead. |
   | **Additional arguments:** | Arguments added to the end of the command, for example `-debug`. |

3. Click **OK**.

As a shortcut, right-click any action in a build file's **Actions** group and choose **Set as Build Command**.

To run the build command:

- Choose **Build | Build Project** or **Build | Build Module**. The commands of all modules being built run one after
  another in a **Haxe Build** tab of the **Run** tool window. Each command's output appears when it has finished, and
  the first failing command stops the build.
- Or right-click the **Build command** row and choose **Run Build Command**. This runs it in a console in the **Run**
  tool window.
- The IDE's standard **Build** before-launch step, which run configurations you create yourself start with, also runs
  the build command of the configuration's module.

When the [compilation server](Compilation-Server) is enabled for the module, build commands that run `haxe` directly
or build a Lime, OpenFL or NME project compile through it. Builds that produce a SWF never use it.

## The Run Haxe action before-launch step

**Run Haxe action** is a before-launch step that runs an action of a build file before a run configuration starts. The
configurations that **Build & run** creates already have one. You can add it to any run configuration: open the
configuration, and in its **Before launch** list add **Run Haxe action**. The **Run Haxe Action** dialog has these
fields:

| Field | Meaning |
|---|---|
| **Build file:** | The build file to build. |
| **Action:** | The action to run: a built-in action of the file or one of your custom actions. |
| **Arguments:** | Arguments added to the end of the action's command. |
| **Add debug arguments when launched with Debug** | When the configuration is started with **Debug**, add the arguments that make the output debuggable. The line below the checkbox shows them, for example **Adds: -debug**. Turn it off if your build file already contains them. |

The step's output appears in the **Build** tool window. If the build fails, the program is not started. In a project
that is not trusted, the step does not compile and the program is not started.

## Custom actions

A custom action is a command line of your own, attached to a build file. It appears in the file's **Actions** group
next to the built-in actions and works like them: you can run it, use it as the build command, and pick it in a
**Run Haxe action** step or a **Haxe Action** run configuration.

To add one:

1. Right-click the build file's **Actions** group (or one of its actions) and choose **Add Action…**.
2. Fill in the **Add Action** dialog:

   | Field | Meaning |
   |---|---|
   | **Name:** | The name shown in the **Actions** group. |
   | **Command:** | The command line to run. |
   | **Work directory:** | Where the command runs. It starts as `${moduleRoot}`; clear it to run in the build file's working directory. |

3. Click **OK**.

To change or delete a custom action, right-click it and choose **Edit Action…** or **Remove Action**. Built-in actions
cannot be edited.

The command and the work directory can use these variables:

| Variable | Expands to |
|---|---|
| `${target}` | The target selected for the file, for example `html5`. Only in the command, and only for Lime, OpenFL and NME files; elsewhere it stays as written. |
| `${serverPort}` | The port of the [compilation server](Compilation-Server), which is started when needed. Only in the command; it stays as written while the compilation server is disabled. |
| `${moduleRoot}` | The module's root folder. |
| `${projectRoot}` | The project's root folder. |

For example, a release build of the selected target, for a `project.xml` in the module's root folder:

```bash
haxelib run lime build project.xml ${target} -release
```

> [!NOTE]
> The command runs directly, not through a shell, so shell syntax such as `|`, `>` or `&&` does not work. To use it,
> call the shell yourself, for example `sh -c "..."` or `cmd /c ...`. A program name without a path, such as `haxe`,
> is looked up on the `PATH`, not in the Haxe SDK. On Windows, `.bat` and `.cmd` programs on the `PATH` are found too.

For commands that do not belong to a build file, such as a formatter or a linter, use [tools](Tools) instead.

## Running a single haxe command

**Execute Haxe Command** in the toolbar of the **Haxe** tool window asks for **Arguments passed to the haxe compiler:**
and runs the project's default haxe with them, in the project folder. It remembers the last arguments you entered.

## Where output appears

| What runs | Where its output appears |
|---|---|
| Actions, custom actions, the **Run Build Command** entry, [tools](Tools), **Execute Haxe Command** | A console tab in the **Run** tool window |
| **Build \| Build Project** and **Build \| Build Module** | The **Haxe Build** tab in the **Run** tool window |
| The **Run Haxe action** step, including the compile of **Build & run** | The **Build** tool window, titled with the file and the action, for example **build.hxml: Build** |
| The program started by a run configuration | The **Run** or **Debug** tool window |

In the **Run** tool window consoles, compiler messages such as `Main.hx:12: characters 4-9 : ...` link to the source
line; click the file name to open it. Actions, tools and the **Run Haxe action** step run in a pseudo-terminal, so
when a tool asks a question, you can type the answer in the console.

## Stopping a build

- Commands in the **Run** tool window: click **Stop** in their tab.
- The compile of a **Run Haxe action** step: click **Stop** in the **Build** tool window. This ends the compiler
  process, which also helps when a compile hangs.
