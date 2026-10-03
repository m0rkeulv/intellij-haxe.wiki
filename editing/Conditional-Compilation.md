Haxe code can use `#if`, `#elseif`, `#else` and `#end` to compile different code for different targets and
settings. The IDE evaluates these conditions the way the compiler would for your active build file: branches the
compiler would skip are shown dimmed, but they are still parsed, so you can keep editing them comfortably. This page
explains which defines the IDE uses, what you see in the editor, and how to switch the define set.

For the directives themselves, see the Haxe manual on
[conditional compilation](https://haxe.org/manual/lf-condition-compilation.html).

```haxe
class Main {
	static function main() {
		#if js
		trace("browser or Node.js");
		#elseif (cpp || hl)
		trace("native or HashLink build");
		#else
		#error "This target is not supported"
		#end

		#if (haxe_ver >= 4.3)
		trace("Haxe 4.3 or later");
		#end
	}
}
```

## Which defines the IDE uses

The IDE follows one build configuration for the whole project: the **active build file** (see
[Build Files](Build-Files#the-active-build-file)). Every Haxe file in the project, and in its libraries, is evaluated
against the defines of that build file. Its defines come from these sources:

| Source | Defines |
|---|---|
| The active build file | Every `-D name` and `-D name=value` of an hxml file. For an hxml file that chains several compilations with `--next`, only the selected section counts. For Lime, OpenFL and HXP project files, the defines the file sets for the selected target, once the plugin has evaluated the file (see [Build Files](Build-Files#how-lime-openfl-nme-and-hxp-files-are-read)). For NME files, the `<haxedef>` and `<define>` entries as written in the file; the NME target does not change them. See [Targets and Sections](Targets-and-Sections). |
| The build's target | The defines of the Haxe target the build compiles to. See the table below. |
| The Haxe version | `haxe_ver` and `haxe`, plus `haxe3`, `haxe4` and `haxe5` up to the major version (for a 4.x version: `haxe3` and `haxe4`). By default the version is the module's language level; see [The Haxe version](#the-haxe-version). |
| The HashLink version | `hl_ver`, read from the Haxe SDK's standard library, unless the build file sets it itself. |
| A custom target | `custom_target` and `target.name`, when the module has a **Custom target**. See [Defines and Custom Targets](Defines-and-Custom-Targets). |
| **Define overrides** | Defines you add, change or remove for the module that contains the active build file, in the **Haxe** tool window. They only affect the IDE and are never added to your builds. See [Defines and Custom Targets](Defines-and-Custom-Targets). |

A define set without a value counts as `1`, as with the compiler. A project with a single build file uses that file
automatically. If the project has several build files and none is marked active, none of these defines are set, not
even `haxe_ver`.

The target defines the IDE sets:

| Target | Defines |
|---|---|
| JavaScript | `js` |
| HashLink | `hl` |
| C++ | `cpp`, `sys` |
| Cppia | `cppia` |
| Neko | `neko`, `sys` |
| Flash | `flash` |
| PHP | `php`, `sys` |
| Java / JVM | `java`, `jvm`, `sys` |
| C# | `cs`, `sys` |
| Python | `python` |
| Lua | `lua` |
| Interpreter (`--interp`) | `eval` |

For a Lime, OpenFL or HXP project file, the Haxe target follows the selected target, for example `js` for HTML5 and
`cpp` for the desktop and mobile targets. An NME file sets no target define.

The IDE analyzes your code as a normal compilation sees it, so `macro` is not defined and `#if macro` branches show
as inactive.

> [!TIP]
> The compiler sets more defines than the IDE knows about; `haxe --help-defines` lists the built-in ones. For an hxml
> build, for example, `-debug` and `-lib` do not add defines in the IDE. If your code depends on a define the IDE
> does not set, add it under **Define overrides**.

### The Haxe version

`#if (haxe_ver >= 4.1)` and similar checks are evaluated against the **language level** of the module that contains
the active build file (see [Core Concepts](Core-Concepts#language-levels)), not against the Haxe SDK. To use the SDK's
real version instead:

1. Open **Settings | Build, Execution, Deployment | Compiler | Haxe Compiler**.
2. Clear **Use language level for conditional compilation (haxe_ver)**.

The compilation server always uses its own version, whatever this option says. See
[Compilation Server](Compilation-Server).

## What you see in the editor

### Inactive branches

A branch whose condition is false is inactive. The IDE still parses it as Haxe code and shows its normal syntax
colors, faded toward the editor background. To change how strongly inactive code is faded:

1. Open **Settings | Languages & Frameworks | Haxe | Conditional Compilation**.
2. Set **Dim inactive code toward the background (%):**. 0 keeps the full colors, 100 hides the code. The default is
   40.

Inside an inactive branch:

- The IDE reports no errors and no inspection warnings. Code for other targets often does not resolve, and that is
  expected.
- Typing works as in active code: completion, closing braces, indentation on Enter and **Complete Current Statement**.
  Completion there is best effort.
- Names that refer to active code, for example a class used as a type, still resolve and can be navigated.
- Declarations are not indexed. A class or function that exists only in an inactive branch is not found by **Go to
  Class…** and is not offered by completion in other files until its branch becomes active.

When a condition cannot be evaluated, for example because it contains an error, its branch is treated as inactive.

### Colors of directives and conditions

The colors are in **Settings | Editor | Color Scheme | Haxe**, in the **Conditional compilation** group:

| Entry | Used for |
|---|---|
| **Conditional code** | The directives `#if`, `#elseif`, `#else` and `#end`, and the text of their conditions. |
| **Defined flag** | A name in a condition that is currently defined. Bold by default. |
| **Undefined Flag** | A name in a condition that is not defined. |
| **Error directive** | The whole `#error` line. |

**Conditional code** does not change the contents of inactive branches; those keep their own colors, dimmed by the
setting above.

### Folding

Each branch of a multi-line `#if` block can be folded; the folded text shows the directive and its condition. To fold
inactive branches automatically when a file opens, open **Settings | Editor | General | Code Folding** and select
**Haxe: Unused conditionally compiled code: #if/#else/#elseif/#end**.

## Seeing and switching the define set

- **See the defines**: in the **Haxe** tool window, the active build file is shown in bold with **(Active)**. Its
  **Defines** group lists the defines the file sets, and **IDE environment | Define overrides** lists your overrides.
  See [The Haxe Tool Window](The-Haxe-Tool-Window).
- **Switch the build configuration**: right-click another build file and choose **Set as Active Build File**, or pick
  another target or section under the active build file. See [Build Files](Build-Files#the-active-build-file) and
  [Targets and Sections](Targets-and-Sections).
- **Toggle one define from the editor**: put the caret on a name in a condition and use **Show Context Actions**. For a
  defined name the IDE offers **Undefine flag 'name'**, for an undefined one **Define flag 'name'**. The action edits
  the **Define overrides** of the module that contains the active build file, so your build is not affected. It is
  only offered when there is an active build file.
- **Complete a define name**: inside a condition, basic completion offers the currently defined names with their
  values. See [Code Completion](Code-Completion).

When the define set changes, the IDE re-reads the files that contain conditional compilation in the background, and
open editors update their highlighting.

## Checks on conditions

The IDE reports, as an error on the condition, the problems that make the compiler stop. One error is shown per
condition. Typical problems:

| Problem | Example | Message |
|---|---|---|
| An invalid version string | `#if (version("banana") > version("1.0.0"))` | **Invalid version string "banana". Should follow SemVer.** |
| A version compared with a shortened number | `#if (hl_ver >= version("1.12.0"))` while `hl_ver` is `1.13` | **Invalid version "1.13": a version comparison needs all three major.minor.patch parts - did you mean "1.13.0"?** |
| A function other than `version()` | `#if (foo("x"))` | **Invalid condition expression** |

Conditions the compiler never evaluates are not checked: a condition inside an inactive branch, or an `#elseif` after
a branch that was taken. Comparing an undefined name, as in `#if (my_level > 3)`, is not an error: the comparison is
false, and only `!=` is true.

The **Conditional Compilation (Preprocessing)** inspection checks the structure of `#if` blocks: a missing `#if` or
`#end`, an `#elseif` after `#else`, a second `#else`, and a duplicate `#end`. See
[Diagnostics and Inspections](Diagnostics-and-Inspections).

## #error

`#error "message"` stops the compilation with that message when the compiler reaches it in an active branch. In the
editor, the IDE colors the whole line with **Error directive**; it does not report it as a problem.

## Formatting inactive branches

By default, **Reformat Code** formats inactive branches with the same rules as active code, as long as they parse.
The options are on the **Conditional Compilation** tab of **Settings | Editor | Code Style | Haxe**. See
[Formatting and Code Style](Formatting-and-Code-Style#conditional-compilation).
