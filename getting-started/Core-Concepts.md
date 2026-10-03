This page explains the ideas the rest of the plugin builds on: modules, build files, the active build file, targets,
the per-module environment, language levels and project trust. Each section is short and links to the page that
covers the topic in full.

In 2.0, your build files are the source of truth. The plugin reads them to learn what to compile, which libraries to
add and which defines are set. The **Haxe** tool window (**View | Tool Windows | Haxe**) shows what it found and holds
the few settings a build file cannot express.

## Modules

A project consists of one or more modules, as everywhere in IntelliJ IDEA. A Haxe module is a plain IntelliJ IDEA
module that contains Haxe code and build files; it needs no special module type.

The **Haxe** tool window shows the project as the top node, with one node per module below it:

- The module whose folder is the project folder is shown as the project node itself, without a module node of its own.
- Build files directly in the project folder that belong to no module also appear under the project node.
- To turn a subfolder that holds its own Haxe project into a module, click **Add Module from Folder** in the tool
  window's toolbar.

The project node and each module node have the same groups: **Compilation**, **IDE environment** and
**Build files**, plus **Tools** when the module has any. See [The Haxe Tool Window](The-Haxe-Tool-Window).

## Build files

A build file describes how to compile your code. The plugin understands these kinds:

| Kind | Files |
|---|---|
| hxml | `*.hxml` |
| Lime and OpenFL | project files such as `project.xml` |
| NME | `*.nmml` |
| HXP | `*.hxp` (Beta) |

The plugin detects build files at the top level of the project folder and of each module's folder. You can add build
files from other folders yourself. Under each build file, the tool window shows its **Target**, its **Defines**, its
**Libraries** and its **Actions**, the commands you can run for it. See [Build Files](Build-Files).

## The active build file

One build file in the project is the **active build file**. The tool window shows it in bold, marked **(Active)**.

The editor can follow only one build configuration at a time, so the active build file decides how your code is
analyzed: its defines and libraries drive code analysis, for example which `#if` branches are active. To change it,
right-click another build file and choose **Set as Active Build File**. When a project has exactly one build file,
it becomes active on its own.

Each module's libraries come from its current build file: the active build file when the module owns it, otherwise
the file its **Build command** uses. A module with neither gets the libraries of all its build files. They appear
under **External Libraries** in the **Project** view. See
[Libraries and Haxelib](Libraries-and-Haxelib) and [Conditional Compilation](Conditional-Compilation).

## Targets and sections

The **Target** row under a build file shows what the file compiles to:

- **hxml:** the target is written in the file (`--hl`, `--js`, `--cpp`, ...), so the row only displays it.
- **Lime, OpenFL, NME and HXP project files:** one file can build for many targets. Click the **Target** row to
  choose one. The choice is remembered per file and decides the target of the file's actions and code analysis. An
  HXP script (an `.hxp` file that is not a Lime project) has no **Target** row; see [Build Files](Build-Files).
- **hxml with `--next`:** a file that chains several compilations gets an extra **Section** row. The section you pick
  is the one the tree, the library list and test runs follow.

See [Targets and Sections](Targets-and-Sections).

## Building: the Compilation group

The **Compilation** group of a module has two rows:

- **Build command:** the command that **Build | Build Project** and **Build | Build Module** run for this module,
  usually the default action of one of its build files. Until you set it, it reads **(not set)**. See
  [Building and Running](Building-and-Running).
- **Compilation server:** whether this module's builds and compiler-backed editor features use the Haxe compilation
  server (Beta). Click the row to switch it on or off for the module. The server must also be enabled for the project
  in **Settings | Build, Execution, Deployment | Build Tools | Haxe**. See [Compilation Server](Compilation-Server).

## The IDE environment

The **IDE environment** group holds per-module settings that live in the IDE, not in your build files:

| Row | What it sets | Default |
|---|---|---|
| **SDK** | The Haxe SDK this module compiles and is analyzed with | The project default from **Settings \| Build, Execution, Deployment \| Build Tools \| Haxe** |
| **Language level** | The Haxe version the editor assumes; see [Language levels](#language-levels) | The project default from **Settings \| Build, Execution, Deployment \| Compiler \| Haxe Compiler** |
| **Define overrides** | Defines to add, override or remove for code analysis. They are never added to build commands. | None |
| **Custom target** | A `--custom-target` name for code analysis. It defines `custom_target` and `target.name`, and activates `<Module>.<name>.hx` files. | None |

Click the **SDK**, **Language level** or **Custom target** row to change it. To add a define, right-click
**Define overrides** and choose **Add Define…**. To edit the SDK, the defines and the custom target in one dialog,
right-click the group and choose **Configure Environment…**. A row that reads **Project default (…)** follows the
project-wide setting and shows its current value in parentheses. See
[Defines and Custom Targets](Defines-and-Custom-Targets) and [Installation](Installation#choose-the-sdk-a-project-uses).

## Language levels

A language level is a Haxe version: **3.4**, **4.0**, **4.1**, **4.2**, **4.3** or **5.0**. It tells the editor which
language features your code may use. When code uses a feature that is newer than the module's level, the editor
reports it, for example:

> Null coalescing operators require Haxe 4.3 or higher (module language level is 4.2)

The quick fix **Set language level to 4.3** raises the module's level.

The project default is set in **Settings | Build, Execution, Deployment | Compiler | Haxe Compiler**, field
**Default language level:**. Its default is **Use compiler level (…)**: each module gets the level that matches the
Haxe version of its SDK. A version between two levels counts as the lower one. When no Haxe SDK is registered, the
latest level applies. The same page has a table with a **Language level** for each module; the **Language level**
row in the tool window edits the same setting.

With **Use language level for conditional compilation (haxe_ver)** selected (the default), `#if (haxe_ver ...)` blocks
are evaluated against the language level instead of the SDK's version. See
[Conditional Compilation](Conditional-Compilation) and [Diagnostics and Inspections](Diagnostics-and-Inspections).

## Project trust

Building Haxe code runs code from the project: compiler macros, `.hxp` scripts and project-local tools. Until you
trust a project, the plugin runs none of it. You can still browse and edit the code, but Lime, OpenFL, NME and HXP
files are not evaluated, the compilation server does not start, and builds ask for trust first. See
[Your First Project](Your-First-Project#trust-the-project).

## Where the configuration is stored

| What | Where |
|---|---|
| What to compile, libraries, defines, targets | Your build files |
| Added and hidden build files, the active build file, the IDE environment (except the language level), build commands, the per-module **Compilation server** switch, custom actions and tools | `.idea/haxeBuildConfig.xml` in the project |
| **Build Tools \| Haxe** settings | `.idea/haxeBuildTools.xml` |
| **Haxe Compiler** settings, including language levels | `.idea/haxeCompiler.xml` |
| The selected target and section of each build file | Your personal workspace file, `.idea/workspace.xml`, not shared |
| Registered SDKs | The IDE, per machine |

The project stores only the names of the SDKs it uses. When you share the `.idea` folder, give your SDKs the same
names on every machine, or choose an SDK again after opening the project. A module SDK that is not registered on
this machine shows in red in the **SDK** row.
