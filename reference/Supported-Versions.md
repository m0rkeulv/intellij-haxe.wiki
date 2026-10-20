This page lists the IntelliJ IDEA versions the plugin runs in, the Haxe versions each feature needs, and the runtimes
and tools the debuggers, profilers and test runner work with. "Tested with" names the versions the plugin's
debugger test matrix runs against. A minimum is only given where the plugin checks it or documents it.

## IntelliJ IDEA

| IntelliJ IDEA | Build numbers | Plugin 2.0 |
|---|---|---|
| 2026.3 | 263.* | Supported |
| 2026.2 | 262.* | Supported |
| 2026.1 and older | 261.* and lower | Not supported |

A later IntelliJ IDEA version needs a later plugin release. You can see your version and build number under
**Help | About** (on macOS: **IntelliJ IDEA | About IntelliJ IDEA**).

### Free use and the Ultimate subscription

Since version 2025.3, JetBrains ships IntelliJ IDEA as a single download. Its core features are free, and an
IntelliJ IDEA Ultimate subscription unlocks the rest. See the JetBrains
[FAQ on the unified IntelliJ IDEA](https://lp.jetbrains.com/intellij-idea-unified-faq/).

- The [profilers](Profiling-Overview) need an Ultimate subscription. They build on the IDE's own profiler, which is
  an Ultimate feature.
- [Flash and AIR debugging](Debugging-Flash-and-AIR) and registering a Flex/AIR SDK need an Ultimate subscription
  too. They rely on JetBrains' Flash/Flex plugin (see below), which works only with IntelliJ IDEA Ultimate. Running AIR
  applications works without it when the `AIR_SDK` environment variable names the AIR SDK.
- The [project diagram](Libraries-and-Haxelib#the-project-diagram) needs an Ultimate subscription too. The IDE's
  **Diagrams** plugin draws it, which comes only with IntelliJ IDEA Ultimate.
- Everything else works without a subscription.

### Plugins the Haxe plugin uses

The plugin needs two plugins that come bundled with IntelliJ IDEA: **Java** and **JSON**. If you disabled one of them,
enable it again under **Settings | Plugins**.

These plugins are optional. Without them, only the feature in the right column is missing.

| Plugin | Adds |
|---|---|
| [Flash/Flex](https://plugins.jetbrains.com/plugin/14508-flash-flex) (JetBrains, IntelliJ IDEA Ultimate only) | Debugging Flash and AIR programs and tests, and registering Flex/AIR SDKs in the IDE. See [Debugging Flash and AIR](Debugging-Flash-and-AIR). |
| **Diagrams** (bundled, IntelliJ IDEA Ultimate only) | The [project diagram](Libraries-and-Haxelib#the-project-diagram) of a build file's libraries. |
| [GLSL](https://plugins.jetbrains.com/plugin/18470-glsl) | GLSL highlighting inside OpenFL shader metadata such as `@:glFragmentSource`. |
| **Natural Languages** (bundled) | Grammar checks in Haxe comments, doc comments and strings. |

## Haxe

The plugin accepts a Haxe SDK of any version. What it expects from your code depends on the module's
[language level](Core-Concepts#language-levels), and some features need a minimum compiler version.

### Language levels

The language levels are **3.4**, **4.0**, **4.1**, **4.2**, **4.3** and **5.0**. By default a module follows the
version of its Haxe SDK; a version between two levels uses the lower one. You can set a level per module or for the
whole project; see [Settings Reference](Settings-Reference#haxe-compiler).

The plugin checks these language features against the level. For constructs with an older and a newer spelling it
offers fixes that convert between them; see
[Diagnostics and Inspections](Diagnostics-and-Inspections#language-levels-and-syntax-migration).

| Level | Language features that need it |
|---|---|
| 4.0 | Arrow functions, `final`, `extern` on fields, `enum abstract`, key-value iterators, intersection types, `case var` patterns |
| 4.1 | `catch` without a type |
| 4.2 | Abstract classes and methods, rest arguments, module-level fields and functions |
| 4.3 | Null coalescing (`??`, `??=`), safe navigation (`?.`), local `static` variables, default type parameters |
| 5.0 | Private property accessors, binary literals (`0b...`; a warning only) |

From level 4.0 on, the plugin also flags syntax that Haxe 4 replaced: custom property accessor names, identifiers
named `operator` or `overload`, the metadata forms `@:enum abstract`, `@:final` and `@:extern`, and the old API
spellings `Std.instance`, `untyped __js__` and `untyped __php__`. From 4.1 on it flags `Std.is`.

### Haxe versions per feature

| Feature | Needs |
|---|---|
| Editing, building and running | No minimum is checked |
| [Debuggers](#debuggers): HashLink, HXCPP (IntelliJ), interpreter, JavaScript | Haxe 4.1 or later; tested with 4.1.5, 4.2.5, 4.3.0, 4.3.7 and 5.0.0-preview.1 |
| [Compiler diagnostics](Diagnostics-and-Inspections#compiler-diagnostics) | Haxe 4.3.5 or later, or Haxe 3.4.7 |
| Macro-generated members in completion and resolution, [preview of macro-generated code](Refactoring-and-Navigation#preview-of-macro-generated-code) and **Show Post-Macro File** | Haxe 4.3 or later |
| Compiler-only completion, Find Usages and Go to Declaration through the [compilation server](Compilation-Server) | No fixed minimum: the plugin uses only the requests the running compiler reports as supported. Haxe 3.4.7 answers them too; its Find Usages lists direct usages only |
| A [display process](Compilation-Server#where-editor-requests-go) that answers only the editor | Haxe 4.0 or later (`--server-connect`), or Haxe 3.4.7 (`--wait stdio`) |
| [hxcpp Profiler](Profiling-HXCPP) | Haxe 4.3 or later |
| [hxcpp Tracy profiler](Profiling-HXCPP) | Haxe 5 |

The compilation server features were verified against Haxe 4.3.7 and Haxe 5.0.0-preview.1, and the ones Haxe 3 has
against Haxe 3.4.7. See [Compilation Server](Compilation-Server#haxe-versions).

With programs compiled by Haxe 4.1 or 4.2, the HashLink debugger shows a few details less precisely; see
[Older Haxe versions](Debugging-HashLink#older-haxe-versions).

## Debuggers

The debugger test matrix runs every debugger below against Haxe 4.1.5, 4.2.5, 4.3.0, 4.3.7 and 5.0.0-preview.1, on
Windows and Linux. See [Debugging Overview](Debugging-Overview) for which debugger fits which target.

| Debugger | Also needs | Tested with |
|---|---|---|
| [Interpreter](Debugging-with-the-Interpreter) | Nothing beyond Haxe. It runs the `haxe` of the module's Haxe SDK. | The Haxe versions above |
| [HashLink](Debugging-HashLink) | HashLink 1.13 or later | HashLink 1.13, 1.14, 1.15 and the nightly build on Windows; the nightly build on Linux |
| [HXCPP (IntelliJ)](Debugging-HXCPP) | hxcpp, a C++ compiler and the `intellij-hxcpp-debug-server` haxelib in the debugged program | The Haxe versions above; hxcpp and the C++ compiler are not pinned |
| [JavaScript](Debugging-JavaScript) | Node.js 18 or later; in a browser, Firefox or a Chromium-family browser | Node.js 24.18.0 and 26.5.0; the browsers are not pinned |

HashLink releases 1.13 to 1.16 ship Windows binaries only, so the Linux tests use the nightly build. Check the
[HashLink releases](https://github.com/HaxeFoundation/hashlink/releases) for current builds.

The JavaScript debugger runs a debug adapter on Node.js: the **Firefox DAP adapter**
([vscode-firefox-debug](https://open-vsx.org/extension/firefox-devtools/vscode-firefox-debug) 2.15.0) for Firefox, and
the **js-debug adapter (Chromium, Node.js)** ([vscode-js-debug](https://github.com/microsoft/vscode-js-debug) 1.117.0)
for Chromium-family browsers and Node.js programs. The plugin downloads an adapter only when you click **Download** in
the run configuration; see [Download the debug adapter](Debugging-JavaScript#download-the-debug-adapter). Node.js
versions older than 18 are refused. Get Node.js from [nodejs.org](https://nodejs.org).

The **HXCPP (vshaxe)** and **HXCPP (legacy)** debuggers and the Flash and AIR debugger are not part of the test
matrix. Flash and AIR debugging needs a Flex/AIR SDK and the Flash/Flex plugin, and so an IntelliJ IDEA Ultimate
subscription.

## Profilers

> [!NOTE]
> **Experimental.** **IntelliJ IDEA Ultimate.**

| Profiler | Needs |
|---|---|
| [HashLink Profiler](Profiling-HashLink) | A HashLink runtime with the built-in profiler. The [HashLink wiki](https://github.com/HaxeFoundation/hashlink/wiki/Profiler) lists it since HashLink 1.11 on Windows and 1.12 on Linux; HashLink 1.14 added macOS. |
| [hxcpp Profiler](Profiling-HXCPP) | Haxe 4.3 or later |
| [hxcpp Tracy](Profiling-HXCPP) | A Haxe 5 build and an hxcpp from GitHub that includes the Tracy client; the hxcpp release on lib.haxe.org (4.3.2) has none. The plugin speaks the client protocols of Tracy 0.11, 0.12, 0.13 and 0.14. |
| [Flash Profiler](Profiling-Flash-and-AIR) | An AIR application: AIR 3.4 or later, and SWF version 17 or later. SWF files in the standalone Flash Player cannot be profiled. |
| [JavaScript Profiler](Profiling-JavaScript) | A Chromium-family browser |

See each profiler's page for its full requirements, and [Profiling Overview](Profiling-Overview) for what they share.

## Unit tests

> [!NOTE]
> **Beta.**

The test runner supports utest, munit, buddy and tink_unittest. It checks no framework version. The reporter it adds
to test builds compiles with Haxe 3.4.7 and later; tink_unittest itself needs Haxe 4, as its tink_core dependency
does. See [Unit Tests](Unit-Tests).

| Tests built for | Run on |
|---|---|
| Interpreter, HashLink, Neko, JVM (`--jvm`), desktop C++ | The matching runtime |
| JavaScript | Node.js; `html5` builds of Lime and OpenFL projects run in a Chromium-family browser, which needs Node.js 18 or later and the **js-debug adapter (Chromium, Node.js)** |
| Flash and AIR | `adl` from the Flex/AIR SDK, or from the AIR SDK that the `AIR_SDK` environment variable points to |

Debugging tests works for the interpreter, HashLink, desktop C++, JavaScript run by Node.js, and Flash and AIR.
Debugging JavaScript tests needs Node.js 18 or later and the **js-debug adapter (Chromium, Node.js)** described under
[Debuggers](#debuggers). Debugging Flash and AIR tests needs the Flash/Flex plugin, and so an IntelliJ IDEA Ultimate
subscription.
