The Haxe compilation server is a Haxe compiler that keeps running in the background. The plugin uses it to make
builds faster and to give the editor answers that only the real compiler knows, such as code that macros generate.
This page explains how the plugin runs the server, how to configure it and which features depend on it.

> [!NOTE]
> **Beta.** The compilation server features work and are supported, but may still change.

## What the compilation server is

When you start Haxe with `--wait <port>`, it does not compile anything. It waits for requests and keeps the files it
has parsed and the modules it has typed in memory. A build started with `--connect <port>` sends its arguments to that
process instead of compiling from scratch, so only what changed is compiled again. The Haxe manual describes this in
[Completion server](https://haxe.org/manual/cr-completion-server.html).

The same process also answers questions from an IDE, such as completion, diagnostics, references and definitions.
Because these answers come from the compiler itself, they include everything your macros add to the program.

## How the plugin runs the server

The server is enabled by default. The plugin starts it the first time something needs it:

- a build that compiles through the server (see [Builds through the server](#builds-through-the-server)),
- an editor feature that asks the compiler (see [Features that use the server](#features-that-use-the-server)),
- a custom action that uses `${serverPort}` (see [Building and Running](Building-and-Running#custom-actions)).

With the default settings, the editor asks the compiler for macro-generated types and members, so the server starts
in the background as soon as completion or code analysis needs them. The first such request for a module compiles the
module's build once through the server, without writing any output files, to fill the server's cache.

The plugin runs one server for each Haxe executable. If your modules use different Haxe SDKs, each SDK gets its own
server, because a server's cache belongs to one compiler version. The servers run on your machine and stop when you
close the project.

### Builds through the server

A build command connects to the server with `--connect <port>` when the server is enabled for the project and the
module, and the command is one of:

- a direct `haxe` compile, such as `haxe build.hxml`,
- a Lime, OpenFL or NME build.

Other commands cannot compile through the server. Builds that produce a Flash SWF never use it either, because the
server produces a broken SWF when the same build is compiled a second time. The editor features still use the server
for these modules.

## Settings

Open **Settings | Build, Execution, Deployment | Build Tools | Haxe** and find the **Compilation Server** section. You
can also open this page from the **Haxe** tool window toolbar: **Haxe Settings | Build Tool Settings…**.

| Option | Default | What it does |
|---|---|---|
| **Enable compilation server (haxe --wait)** | On | Turns the server on or off for the whole project. When it is off, builds compile without the server and no compiler-backed editor feature works. |
| **Server port:** | Empty | Leave it empty to let the plugin pick a free port. If you enter a port, the first server uses it; servers for other SDKs pick free ports. |
| **Server arguments:** | Empty | Extra arguments for the server process, for example `-v` for verbose output. They are placed before `--wait <port>`. |

When you change one of these options or the **Haxe SDK:** on the same page, the plugin stops the running servers. The
next build or editor request starts them again with the new settings.

## Turning the server off for one module

In the **Haxe** tool window, every module has a **Compilation** group with a **Compilation server** row. Click the row
to turn the server on or off for that module. While the server is off for a module, its builds compile without it and
the editor does not ask the compiler about the module's files.

The row shows the current state:

| Row text | Meaning |
|---|---|
| **on (port *n*)** | The server for this module's SDK is running on port *n*. |
| **on (idle)** | The server is enabled but not running. It starts with the next build or editor request. |
| **off** | You turned the server off for this module. |
| **on (not connectable)** | The module has no build command, or its build command cannot compile through the server (see [Builds through the server](#builds-through-the-server)). |
| **disabled (enable in Build Tools settings)** | The server is off for the whole project. Clicking the row opens the settings. |
| **project not trusted — compiler evaluation disabled** | The project is not trusted; see [Project trust](#project-trust). |

See [The Haxe Tool Window](The-Haxe-Tool-Window#compilation) for the rest of the **Compilation** group.

## Features that use the server

Most editor features that use the server are switched on and off on the compiler settings page:
**Settings | Build, Execution, Deployment | Compiler | Haxe Compiler**. The **Haxe** tool window opens it too:
**Haxe Settings | Compiler Settings…**.

| Feature | Setting on the **Haxe Compiler** page | Default | Details |
|---|---|---|---|
| Macro-generated types and members in completion, resolution and **Go to Class** | **Completion sources:** set to **IDE + compiler (adds generated symbols)** or **Compiler only (the compilation server answers every completion)** | **IDE + compiler (adds generated symbols)** | [Code Completion](Code-Completion#compiler-backed-completion) |
| Preview of macro-generated code | Same as above | **IDE + compiler (adds generated symbols)** | [Refactoring and Navigation](Refactoring-and-Navigation#preview-of-macro-generated-code) |
| Completion answered only by the compiler | **Completion sources:** set to **Compiler only (the compilation server answers every completion)** | Off | [Code Completion](Code-Completion#compiler-only) |
| **Find Usages** and **Go to Declaration or Usages** answered by the compiler | **Use compiler for IDE features** | Off | [Refactoring and Navigation](Refactoring-and-Navigation#compiler-backed-navigation) |
| Compiler errors and warnings in the editor, with quick fixes | **Use compiler diagnostics (experimental)** | Off | [Diagnostics and Inspections](Diagnostics-and-Inspections#compiler-diagnostics) |
| Faster builds | **Enable compilation server (haxe --wait)** on the **Build Tools \| Haxe** page | On | [Builds through the server](#builds-through-the-server) |

Every feature in this table also needs the server to be enabled for the project and for the module.

## How the plugin finds the build arguments

The compiler can only answer questions about a file if it gets the same arguments as a build. The plugin takes them
from one build file of the file's module: the project's [active build file](Build-Files#the-active-build-file) if this
module owns it, otherwise the build file of the module's build command.

| Build file | Where the arguments come from |
|---|---|
| hxml | The file itself. For an hxml file that chains several compilations with `--next`, only the selected section is used (see [Targets and Sections](Targets-and-Sections#sections-of-hxml-files)). |
| Lime or OpenFL `project.xml`, HXP project script | The plugin runs `haxelib run lime display` (or `openfl`) for the selected target. The result is reused until the project file changes. |
| NME `.nmml` | The arguments NME generates when the plugin prepares the project. |
| Plain HXP build script | None. Compiler-backed features do not work for modules that only have such a script. |

The define overrides of the module's IDE environment are applied to these arguments (defines you set are added,
defines you removed are dropped), so the compiler sees the same `#if` branches as the editor (see
[Defines and Custom Targets](Defines-and-Custom-Targets#define-overrides)).

Compiler-only completion and the compiler-backed **Find Usages** and **Go to Declaration or Usages** need more: the
module must have a build command (see [Building and Running](Building-and-Running#the-build-command)). Without one,
they show a notification instead.

## Haxe versions

When the plugin connects to a server, it asks which requests the compiler supports and uses only those. Older Haxe
releases therefore support fewer features:

| Feature | Needs |
|---|---|
| Compiler diagnostics | Haxe 4.3.5 or later. The diagnostics request the plugin uses arrived in this release (see the [Haxe 4.3.5 release notes](https://haxe.org/download/version/4.3.5/)). |
| Macro-generated members, preview of macro-generated code | Haxe 4.3 or later. |

Use Haxe 4.3.5 or later to get every compiler-backed feature. See [Supported Versions](Supported-Versions) for the
versions the rest of the plugin needs.

## Project trust

Every compile through the server runs your project's macros, which is project code. The server therefore never starts
in a project you have not trusted, and the compiler-backed editor features stay off.

In an untrusted project, the plugin shows the notification **Haxe: Project Is Not Trusted** once, with a
**Trust Project…** action. If you start the server yourself from the **Haxe Compilation Server** tool window, a
**Trust Project?** dialog asks first. Choose **Trust Project** to trust the project and continue. See
[Your First Project](Your-First-Project#trust-the-project) for the trust prompt when a project opens.

## The Haxe Compilation Server tool window

The **Haxe Compilation Server** tool window shows one tab for each server, named after its SDK. Each tab has:

- the server's console output, starting with the command line it was started with,
- a status view with the modules whose compiler requests fail, request statistics, and **Refresh Server Stats**, which
  shows how much memory the server's cache uses,
- a toolbar with **Start Compilation Server**, **Restart Compilation Server** and **Stop Compilation Server**.

Before any server has started, the tool window shows a short message and a **Start Compilation Server** button.

## Restarting and stopping

- **Restart Compilation Server** starts the server with an empty cache. The plugin also forgets everything it learned
  from the old server and highlights your files again.
- **Stop Compilation Server** stops the server, but the next build or editor request that needs it starts it again.
  To keep it off, turn it off in the settings or for the module.
- Closing a server's tab stops that server and removes its tab.

> [!TIP]
> The plugin does not notice when you edit a file that a macro reads, such as a layout file a build macro turns into
> fields. Use **Restart Compilation Server** to see the new generated members.

## When compiler requests fail

While [compiler diagnostics](Diagnostics-and-Inspections#compiler-diagnostics) are on, the plugin reports when the
compiler cannot answer for a module: the **Compilation server** row in the **Haxe** tool window adds a red
**(compiler requests failing)**. Hover over the row to read the reason, or click the red text to open the
**Haxe Compilation Server** tool window, where the status view shows the full error.

A common reason is that the build itself does not compile, for example because a define override breaks a library.
The error then starts with **Build context does not compile — fix these errors:** and lists the compiler errors. Fix
the build or the override; the plugin tries again with the next request.
