This page lists every settings page the Haxe plugin adds to IntelliJ IDEA, with each option, its default value and the
page that explains it in depth. It also points to the settings that live in the **Haxe** tool window and in run
configurations.

Open the settings with **File | Settings** on Windows and Linux (Ctrl+Alt+S), or **IntelliJ IDEA | Settings** on
macOS (Cmd+,). You can also type an option's name into the search field at the top of the dialog.

## Overview

| Page | Path | Applies to |
|---|---|---|
| [Build Tools: Haxe](#build-tools-haxe) | **Settings \| Build, Execution, Deployment \| Build Tools \| Haxe** | This project |
| [Haxe Compiler](#haxe-compiler) | **Settings \| Build, Execution, Deployment \| Compiler \| Haxe Compiler** | This project |
| [Debugger: Haxe](#debugger-haxe) | **Settings \| Build, Execution, Deployment \| Debugger \| Haxe** | This project |
| [Haxe Profiler](#haxe-profiler) | **Settings \| Build, Execution, Deployment \| Profilers \| Haxe Profiler** | All projects |
| [Documentation](#documentation) | **Settings \| Languages & Frameworks \| Haxe \| Documentation** | All projects |
| [Conditional Compilation](#conditional-compilation) | **Settings \| Languages & Frameworks \| Haxe \| Conditional Compilation** | All projects |
| [Lime, OpenFL and NME targets](#lime-openfl-and-nme-targets) | **Settings \| Languages & Frameworks \| Haxe \| Frameworks** | All projects |
| [Code style](#code-style) | **Settings \| Editor \| Code Style \| Haxe** | The selected scheme |
| [Colors](#colors) | **Settings \| Editor \| Color Scheme \| Haxe** and **HXML** | The selected scheme |
| [Inspections](#inspections) | **Settings \| Editor \| Inspections \| Haxe** | The selected profile |
| [Inlay hints](#inlay-hints) | **Settings \| Editor \| Inlay Hints** | |
| [Code folding](#code-folding) | **Settings \| Editor \| General \| Code Folding** | All projects |
| [Intentions and templates](#intentions-and-templates) | **Settings \| Editor \| Intentions**, **Live Templates**, **File and Code Templates** | |
| [Haxe SDK](#haxe-sdk) | **File \| Project Structure \| Platform Settings \| SDKs** | All projects |

The top-level **Settings | Languages & Frameworks | Haxe** page and its **Frameworks** page only group the pages
below them; they have no options of their own.

## Build Tools: Haxe

**Settings | Build, Execution, Deployment | Build Tools | Haxe** holds the project's Haxe SDK, the tool paths, the
compilation server and the test options. In the **Haxe** tool window, **Haxe Settings | Build Tool Settings…** opens
this page.

| Option | Default | What it does |
|---|---|---|
| **Haxe SDK** | **&lt;No SDK&gt;** | The Haxe SDK of the project. Every module uses it unless you pick another SDK for the module in the **Haxe** tool window. An SDK name shown in red is no longer registered in the IDE. |
| **Haxelib executable** | Empty | The haxelib tool the plugin runs to install libraries, to run Lime, OpenFL, NME and HXP commands, and to run [tools](Tools). Leave it empty to use the haxelib in the Haxe SDK's folder, or else the one on the `PATH`. Library paths are resolved with the Haxe SDK's own **Haxelib executable**, not with this field; see [Which haxelib the plugin uses](Libraries-and-Haxelib#which-haxelib-the-plugin-uses). |

The **Runtime Overrides** section is collapsed until one of its fields is set. Its values apply to this project only
and win over the runtimes set on the [Haxe SDK](#haxe-sdk). An empty field uses the Haxe SDK's value; grayed text in
the field shows the value that applies.

| Option | Default | What it does |
|---|---|---|
| **Neko executable** | Empty | The Neko runtime for Neko programs and tests. Empty falls back to the Haxe SDK, then to the `PATH`. |
| **HashLink executable** | Empty | Currently not used: HashLink run, debug and test configurations ignore it. Set **HashLink executable** on the [Haxe SDK](#haxe-sdk) instead. |
| **NodeJS executable** | Empty | The Node.js runtime for JavaScript tests and the JavaScript debugger. Empty falls back to the Haxe SDK, then to the `PATH`. A run configuration can override it. |
| **Flash player executable** | Empty | The standalone Flash Player that runs swf files. Empty falls back to the Haxe SDK. |
| **Flex/AIR SDK** | **Use the Haxe SDK's Flex/AIR SDK** | The Flex or AIR SDK for Flash and AIR. The list shows the Flex/AIR SDKs registered in the IDE. Registering one needs the Flash/Flex plugin, which works only with an IntelliJ IDEA Ultimate subscription. |

The **Compilation Server** section is **Beta**. See [Compilation Server](Compilation-Server).

| Option | Default | What it does |
|---|---|---|
| **Enable compilation server (haxe --wait)** | On | Runs a background `haxe --wait` process. Builds connect to it for much faster rebuilds, and the compiler-backed editor features need it. Each module can opt out in the **Haxe** tool window. |
| **Server port** | Empty | Empty picks a free port. Modules on different Haxe SDKs get one server per SDK; a fixed port goes to the first server that starts, and the others pick a free port. |
| **Server arguments** | Empty | Extra arguments for the server's `haxe` command line. |

The server only runs in a trusted project. Changing the SDK or a compilation server option stops a running server; it
starts again the next time it is needed.

The **Tests** section is **Beta**. See [Unit Tests](Unit-Tests).

| Option | Default | What it does |
|---|---|---|
| **Live test reporting** | On | utest results show up test by test while the run is in progress. When it is off, or when your utest version does not support it, utest reports at the end of the run. The option affects utest only, and Flash, AIR and `html5` test runs always show utest results while they run. See [Live test reporting](Unit-Tests#live-test-reporting). |

## Haxe Compiler

**Settings | Build, Execution, Deployment | Compiler | Haxe Compiler** sets the language level and the features that
ask the Haxe compiler for information. In the **Haxe** tool window, **Haxe Settings | Compiler Settings…** opens this
page.

> [!NOTE]
> **Beta.** The completion, IDE features and diagnostics options use the compilation server. They need the server
> enabled under [Build Tools: Haxe](#build-tools-haxe) and for the module, and a build file the compiler can read; plain
> HXP build scripts do not work. See
> [How the plugin finds the build arguments](Compilation-Server#how-the-plugin-finds-the-build-arguments).

| Option | Default | What it does |
|---|---|---|
| **Default language level** | **Use compiler level (…)** | The Haxe version editor features assume for modules without their own level. **Use compiler level** follows the version of each module's Haxe SDK; the brackets show the level of the project's SDK. Without an SDK the plugin assumes the newest level. The other choices are fixed levels: **3.4**, **4.0**, **4.1**, **4.2**, **4.3** and **5.0**. See [Core Concepts](Core-Concepts#language-levels). |
| **Use language level for conditional compilation (haxe_ver)** | On | Evaluates `#if (haxe_ver ...)` blocks against the language level. When it is off, the module's real compiler version is used. The compilation server always uses its own version. See [Conditional Compilation](Conditional-Compilation). |
| **Completion sources** | **IDE + compiler (adds generated symbols)** | Where completion and resolve get their symbols. **IDE only (statically resolved)** uses the plugin's own analysis. **IDE + compiler (adds generated symbols)** adds the types and members that macros create; generated members need Haxe 4.3 or later. **Compiler only (the compilation server answers every completion)** turns off the plugin's own suggestions and needs a build command for the module. See [Code Completion](Code-Completion). |
| **Use compiler for IDE features** **(find usages, navigation)** | Off | Find Usages and Go to Declaration ask the compilation server, so members that only exist after macros run are found too. Rename and Safe Delete still use the plugin's own analysis. The module needs a build command. See [Refactoring and Navigation](Refactoring-and-Navigation). |
| **Use compiler diagnostics (experimental)** | Off | Shows the compiler's errors and warnings in the editor. Needs Haxe 4.3.5 or later. See [Diagnostics and Inspections](Diagnostics-and-Inspections). |

The four options below belong to **Use compiler diagnostics (experimental)**. You can change them only while that
option is on.

| Option | Default | What it does |
|---|---|---|
| **Errors and warnings** | On | Compiler and parser errors, deprecation warnings, unresolved identifiers and missing interface fields. |
| **Unused imports** | Off | Unused imports as the compiler sees them after macros. Replaces the plugin's own unused-import inspection while it is on. |
| **Unused code** | Off | Unused local variables and local functions. Replaces the plugin's matching inspections while it is on. The compiler does not report unused fields or methods. |
| **Compiler diagnostics only** | Off | Turns off the plugin's own error checks and inspections, so the compiler is the only source of problems. Syntax coloring and parser errors stay. |

The table at the bottom lists the project's modules, with the columns **Module** and **Language level**. Each row
starts at **Project default (…)**, which follows **Default language level**. Pick a level to override it for one
module. The **Language level** row in the **Haxe** tool window changes the same value.

## Debugger: Haxe

**Settings | Build, Execution, Deployment | Debugger | Haxe** has one option. The page also shows a warning that
explains its risks.

| Option | Default | What it does |
|---|---|---|
| **Render Objects with toString()** | Off | Labels objects in the **Variables** view with the result of their own `toString()` instead of the class name. Applies to the HashLink and HXCPP (IntelliJ) debuggers. This runs code of the debugged program every time a value is shown, which can have side effects. A `toString()` that ends up calling itself crashes HXCPP programs. |

During a HashLink or HXCPP (IntelliJ) debug session, the same switch is also in the settings menu of the
**Variables** view. See [Debugging Overview](Debugging-Overview).

## Haxe Profiler

> [!NOTE]
> **Experimental.** **IntelliJ IDEA Ultimate.** This page is only there when the IDE's profiler is available.

**Settings | Build, Execution, Deployment | Profilers | Haxe Profiler** lists the Haxe profiler configurations. Each
configuration has a name and the options of its profiler type. See [Profiling Overview](Profiling-Overview).

| Profiler type | Option | Default | What it does |
|---|---|---|---|
| **HashLink Profiler** | **Samples per second** | 10000 | How often the HashLink runtime samples the call stacks. See [Profiling HashLink](Profiling-HashLink). |
| **hxcpp Profiler** | None | | The hxcpp sampler always runs every 1 ms; the report is written when the program exits. See [Profiling HXCPP](Profiling-HXCPP). |
| **hxcpp Tracy** | **Compression level (0-9)** | 6 | How tightly the session file is packed after the capture. 0 stores it uncompressed. |
| | **Capture memory allocations (adds runtime overhead)** | On | Records memory allocations, at some runtime cost. |
| | **Collect process CPU (starts the program elevated; Windows and Linux)** | Off | Records the process's CPU use. The program then starts with elevated rights. |
| | **Tracy protocol** | **Detect (the client's broadcast, then probing)** | The Tracy protocol version the plugin offers the program. **Detect** finds the version of the program's Tracy client; a fixed version is offered alone. |
| **Flash Profiler** | None | | The AIR runtime streams its telemetry to the IDE. Works with AIR applications only, not with SWF files in the standalone Flash Player. See [Profiling Flash and AIR](Profiling-Flash-and-AIR). |
| **JavaScript Profiler** | **Sampling interval (µs)** | 1000 | The interval between two samples, from 100 to 1000000 µs. Works with Chromium-family browsers only. See [Profiling JavaScript](Profiling-JavaScript). |

## Languages & Frameworks: Haxe

### Documentation

**Settings | Languages & Frameworks | Haxe | Documentation** controls the editor inside doc comments. See
[Editor Extras](Editor-Extras).

| Option | Default | What it does |
|---|---|---|
| **Highlight code blocks as their language (\`\`\`haxe fences)** | On | Code in fenced blocks gets the highlighting of its language. |
| **Highlight tags and inline code (@param, \`code\`)** | On | Highlights doc tags and inline code. |
| **Complete documentation tags** | On | Offers completion for doc tags such as `@param`. |
| **Enter continues at the previous line's indentation** | On | Pressing Enter in a doc comment keeps the indentation of the line above. |

### Conditional Compilation

**Settings | Languages & Frameworks | Haxe | Conditional Compilation** sets how inactive `#if` branches look. See
[Conditional Compilation](Conditional-Compilation).

| Option | Default | What it does |
|---|---|---|
| **Dim inactive code toward the background (%)** | 40 | How far the colors of inactive branches fade toward the editor background: 0 keeps the full colors, 100 makes the code invisible. |

### Lime, OpenFL and NME targets

**Settings | Languages & Frameworks | Haxe | Frameworks** has one page each for **Lime**, **OpenFL** and **NME**. Each
page is a table of the targets you can select for that build system; the table starts with the built-in targets. See
[Targets and Sections](Targets-and-Sections).

| Column | What it holds |
|---|---|
| **Name** | The name shown in the target selector. |
| **Haxe target** | The Haxe target the build compiles to. For information only; it may stay empty. |
| **Flags** | The command-line flags. The first flag is the tool's target word; extra flags are passed along, for example `-64`. |

The row order is the order of the selector. **Restore Defaults** loads the built-in targets back into the table.

## Editor settings

### Code style

**Settings | Editor | Code Style | Haxe** has the IDE's usual tabs, such as **Tabs and Indents**, **Spaces**,
**Wrapping and Braces** and **Blank Lines**, plus four tabs of its own: **Wrap Rules**, **Imports**, **Conditional
Compilation** and **hxformat**. On the **hxformat** tab, **Use the project's hxformat.json when present** is on by
default: a file with an `hxformat.json` in its folder or above is then formatted by that file instead of the scheme.
To copy the settings of an `hxformat.json` into a scheme instead, choose **Import Scheme | hxformat.json
(haxe-formatter)** from the scheme's menu. See [Formatting and Code Style](Formatting-and-Code-Style).

### Colors

**Settings | Editor | Color Scheme | Haxe** sets the colors of Haxe code. The entries are grouped under **Comments**,
**String**, **Braces and Operators**, **Classes and Modules**, **Parameters**, **Conditional compilation** and
**Xml/Markup literal**, plus **Unparseable data**, **Bad character**, **Metadata**, **Keyword**, **Number**,
**Reification expressions**, **Local variable** and **Injected language**.

**Settings | Editor | Color Scheme | HXML** has the entries **Key**, **Value**, **Comment**, **Include** and
**ClassName**. See [Editor Extras](Editor-Extras).

### Inspections

**Settings | Editor | Inspections | Haxe** lists the plugin's inspections. All of them are on by default; you can turn
each one off or change its severity. See [Diagnostics and Inspections](Diagnostics-and-Inspections).

| Group | Inspections |
|---|---|
| **Code maturity** | **Deprecated symbol** |
| **Compiler diagnostics** | **Compiler errors and warnings**, **Compiler unused imports**, **Compiler unused code**. They report only while [compiler diagnostics](#haxe-compiler) are on. |
| **Declaration redundancy** | **Unused import statement**, **Unused variable**, **Unused field**, **Unused method**, **Unused function** |
| **Naming conventions** | **Type Name Correctness**, **Package Name Correctness** |
| **Probable bugs** | **Interpolated String Quotes**, **Unresolved type**, **Unresolved symbol** |
| **Type compatibility** | **Assignment Type Compatibility**, **Local Variable Initialization**, **Incompatible Type Check**, **'Is' Operator Type Correctness**, **Binary Operator Applicability**, **Unary Operator Applicability**, **Parameter Default Initializer Compatibility** |
| **Validity issues** | **Conditional Compilation (Preprocessing)**, **Duplicate Class Modifiers**, **Duplicate Class Members**, **Duplicate Parameter Name**, **Field Redefinition**, **Final Field is Initialized**, **Inherited Interface Method Signature Compatibility**, **Interface Method Existence**, **Interface Method Signature Compatibility**, **Method Overrides**, **Missing Type Specifier**, **Overridden Method Signature Compatibility**, **Property Accessor Existence**, **Property Accessor Validity**, **Property Cannot Be Final**, **Property is Not a Real Variable**, **Superclass Type Compatibility**, **Superinterface Type Compatibility** |

**NMML Build Directory Inspection** checks NMML project files. It sits directly under **Haxe**.

### Inlay hints

**Settings | Editor | Inlay Hints | Types | Haxe** has these type hints, all on by default: **Enum extractor types**,
**Local variable types**, **capture variable types**, **Field types**, **Return types**, **untyped parameters** and
**for-loop types**.

**Settings | Editor | Inlay Hints | Parameter names | Haxe** has these options:

| Option | Default |
|---|---|
| **Parameter name hints in constructors** | On |
| **Parameter name hints in method and function calls** | On |
| **Parameter name hints in EnumValue constructors** | On |
| **Parameter name hints also for non-literal arguments** | Off |

See [Editor Extras](Editor-Extras).

### Code folding

**Settings | Editor | General | Code Folding** has four Haxe options. Each one, when selected, folds that kind of
region when a file opens. All four are off by default.

- **Haxe: IDEA style regions: /\* region title \*/ ... /\* end region \*/**
- **Haxe: FlashDevelop style regions: /\*{ region title \*/ ... /\*} end region \*/**
- **Haxe: C#/AS3 style regions: /\*# region title \*/ ... /\*# end region \*/**
- **Haxe: Unused conditionally compiled code: #if/#else/#elseif/#end**

### Intentions and templates

- **Settings | Editor | Intentions | Haxe** groups the Haxe intentions under **Imports**, **Declarations**,
  **Strings**, **Types** and **loops**.
- **Settings | Editor | Live Templates | Haxe** has the templates `iter`, `itar`, `ritar`, `pv`, `prv`, `psc`, `psiv`,
  `psv`, `prsv`, `pf`, `prf`, `psf` and `prsf`.
- **Settings | Editor | File and Code Templates** has the templates **Haxe Class**, **Haxe Interface**, **Haxe Enum**,
  **Haxe Abstract**, **Haxe Module** and **NMML Project File**. On the **Other** tab, the group **Haxe project** holds
  the files the new-project templates create. See [Your First Project](Your-First-Project).

See [Editor Extras](Editor-Extras).

## Haxe SDK

Each registered Haxe SDK has its own settings. Open **File | Project Structure**, select **SDKs** under **Platform
Settings**, and select the SDK. These settings apply in every project that uses the SDK. See
[Installation](Installation) for registering an SDK.

| Option | Default | What it does |
|---|---|---|
| **Haxelib executable** | Filled in when the SDK is added, if found | The haxelib tool of this SDK. The plugin uses it to resolve the libraries of your build files; see [Which haxelib the plugin uses](Libraries-and-Haxelib#which-haxelib-the-plugin-uses). |
| **Neko executable** | Filled in when the SDK is added, if found | Under **Runtimes**. The Neko runtime. Empty falls back to the `PATH`. |
| **HashLink executable** | Empty | Under **Runtimes**. The HashLink runtime for running, debugging and testing HashLink programs. Empty: the plugin looks at the `HASHLINK_BIN`, `HASHLINK` and `HASHLINKPATH` [environment variables](#environment-variables), then the `PATH`. |
| **NodeJS executable** | Empty | Under **Runtimes**. The Node.js runtime. Empty falls back to the `PATH`. |
| **Flash player executable** | Empty | Under **Runtimes**. The standalone Flash Player. |
| **Flex/AIR SDK** | Empty | Under **Runtimes**. The Flex or AIR SDK for Flash and AIR. Needs the Flash/Flex plugin, which works only with an IntelliJ IDEA Ultimate subscription. |
| **Remove duplicates** | On | Under **Completion**. Removes duplicate completion entries when more than one source provides them. |

Grayed text in an empty **Haxelib executable**, **Neko executable**, **HashLink executable** or **NodeJS executable**
field shows the tool the plugin finds by itself: the haxelib in the SDK folder, or the tool on the `PATH`.
[Build Tools: Haxe](#build-tools-haxe) can override some of these paths for one project.

## Settings in the Haxe tool window

Each module's settings live in the **Haxe** tool window, under the module's **IDE environment** and **Compilation**
nodes and in the context menu of its build files. See [The Haxe Tool Window](The-Haxe-Tool-Window).

| Setting | Where | Default | Read more |
|---|---|---|---|
| Haxe SDK | **IDE environment \| SDK**, or **Configure Environment…** | **Project default (…)**: the SDK from [Build Tools: Haxe](#build-tools-haxe) | [Core Concepts](Core-Concepts) |
| Language level | **IDE environment \| Language level** | **Project default (…)**: the default from [Haxe Compiler](#haxe-compiler) | [Core Concepts](Core-Concepts) |
| Define overrides | **IDE environment \| Define overrides**, or **Configure Environment…** | None | [Defines and Custom Targets](Defines-and-Custom-Targets) |
| Custom target | **IDE environment \| Custom target**, or **Configure Environment…** | None | [Defines and Custom Targets](Defines-and-Custom-Targets) |
| Build command | **Compilation \| Build command** | **(not set)**: **Build Project** skips the module | [Building and Running](Building-and-Running) |
| Compilation server | **Compilation \| Compilation server** | On | [Compilation Server](Compilation-Server) |
| Active build file | **Set as Active Build File** on a build file | | [Build Files](Build-Files) |
| Tests build file | **Mark as Tests Build File** on a build file | None | [Unit Tests](Unit-Tests) |
| Working directory | **Set Working Directory…** on an hxml build file | | [Build Files](Build-Files) |
| Selected target or section | The build file's **Target** or **Section** row | | [Targets and Sections](Targets-and-Sections) |

Define overrides only affect the IDE's code analysis; they are never added to build commands. The **Compilation
server** row only has an effect while the server is enabled under [Build Tools: Haxe](#build-tools-haxe).

## Settings in run configurations

Program-specific settings, such as the file to run, the browser or the Node.js executable, live in the run
configurations. The plugin adds these types:

- Under the **Haxe** group: **HashLink Application**, **HXCPP Application (IntelliJ)**, **HXCPP Application
  (vshaxe)**, **HXCPP Application (legacy)**, **Haxe Interpreter**, **Haxe Web Browser**, **Haxe Flash
  Application**, **Haxe AIR Application**, **Neko Application** and **Haxe Action**.
- **Haxe Unit Tests**.
- The before-launch step **Run Haxe action**, which runs an action of a build file before a run configuration starts.
  See [Building and Running](Building-and-Running#the-run-haxe-action-before-launch-step).

See [Run Configurations](Run-Configurations) for every field. The JavaScript debugger takes its browsers from the
IDE's **Settings | Tools | Web Browsers and Preview** page.

## Environment variables

The plugin reads these environment variables. The IDE must have been started with them set.

| Variable | What it is used for |
|---|---|
| `HASHLINK_BIN`, `HASHLINK`, `HASHLINKPATH` | Where to find `hl` when the Haxe SDK has no **HashLink executable**. Each may point to the executable or to its folder. The `PATH` comes after them. |
| `AIR_SDK` | Flash and AIR tests: where to find the AIR SDK's `adl` when no Flex/AIR SDK is selected. |
| `HAXEPATH` | The folder suggested when you add a Haxe SDK. |
| `HAXE_STD_PATH` | When you add a Haxe SDK: the standard library folder to use instead of the SDK's `std` folder. |
| `NEKOPATH`, `NEKO_INSTPATH` | When you add a Haxe SDK: where to look for the Neko executable. |

## Where the settings are saved

Project settings are saved in the project's `.idea` folder:

| File | Holds |
|---|---|
| `haxeBuildTools.xml` | [Build Tools: Haxe](#build-tools-haxe) |
| `haxeCompiler.xml` | [Haxe Compiler](#haxe-compiler), including the module language levels |
| `haxeDebuggerSettings.xml` | [Debugger: Haxe](#debugger-haxe) |
| `haxeBuildConfig.xml` | The per-module settings of the **Haxe** tool window except the language level: environment, build command, **Compilation server** switch, build files, actions and tools |
| `haxeFormatter.xml` | The `hxformat.json` chosen with **Use as Haxe Formatting Rules** |

The selected target and hxml section of each build file are saved per user, in the project's `workspace.xml`. The
pages marked "All projects" in the [overview](#overview) are saved with the IDE's own settings.
