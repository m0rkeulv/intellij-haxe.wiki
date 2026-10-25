A Lime, OpenFL, NME or HXP project file can build for many platforms, so you pick a **target** for it. An hxml file
names its target itself, but it can chain several compilations with `--next`; you pick the **section** the IDE
follows. This page explains both and what your choice changes.

Both choices are made in the **Haxe** tool window, under the build file (see
[The Haxe Tool Window](The-Haxe-Tool-Window)). The **Context** widget in the status bar shows the build file a source
file is analyzed under, with its target or section, but does not change them; see [Resolve Context](Resolve-Context).

## Targets of Lime, OpenFL, NME and HXP project files

Under the build file, the **Target** row shows the selected target, for example **Target  HTML5 ▾**. To change it:

1. Click the target in the **Target** row, or right-click the row and choose **Select Target**.
2. Pick a target in the **Select Target** list.

The plugin re-reads the file for the new target in the background, then updates the tree, the module libraries under
**External Libraries** and code analysis (see [What your choice changes](#what-your-choice-changes)).

Each build file remembers its own target. The choice is a personal setting: it is saved in your workspace, not with
the project, so it is not shared through version control. A file you never chose a target for uses the default:
**HTML5** for Lime and OpenFL files, **Desktop (C++)** for NME files. HXP project files use the Lime list. A plain HXP
script has no target.

![Two build files in the Haxe tool window, one with the Windows target, one with HTML5](images/cropped/targets-two-build-files.png)

<sub>Two project files of one module, each with its own target</sub>

### Built-in targets

The target names come from a list you can edit (see below). Out of the box, Lime and OpenFL offer these targets; the
second column is the word passed to the `lime` or `openfl` tool:

| Target | Tool target |
|---|---|
| HTML5 | `html5` |
| Windows, Mac OS, Linux | `windows`, `mac`, `linux` |
| HashLink | `hl` |
| Neko | `neko` |
| Flash | `flash` |
| Adobe AIR | `air` |
| Android, iOS, tvOS | `android`, `ios`, `tvos` |
| Electron | `electron` |
| WebAssembly | `webassembly` |
| Raspberry Pi | `rpi` |

NME offers these targets; the second column is the word passed to the `nme` tool:

| Target | Tool target |
|---|---|
| Desktop (C++) | `cpp` |
| Cppia | `cppia` |
| Windows, Windows Arm64, WinRT / UWP | `windows`, `arm64`, `winrt` |
| Mac OS, Linux | `mac`, `linux` |
| HTML5 (jsprime) | `html5` |
| Neko | `neko` |
| Flash | `flash` |
| Android, Android (library view), Android (simulator) | `android`, `androidview`, `androidsim` |
| iOS, iOS (device debugging), iOS (simulator), iOS (library view) | `ios`, `iphone`, `iphonesim`, `iosview` |
| watchOS, watchOS (simulator) | `watchos`, `watchsimulator` |
| Raspberry Pi | `rpi` |
| RG350 console | `rg350` |

Not every target can be built on every host system; iOS, for example, needs macOS. See the Lime documentation on the
[basic commands and targets](https://lime.openfl.org/docs/command-line-tools/basic-commands/).

### Editing the target list

The lists live in **Settings | Languages & Frameworks | Haxe | Frameworks**, with one page each for **Lime**,
**OpenFL** and **NME**. They apply to all your projects. Each row has:

| Column | Meaning |
|---|---|
| **Name** | The name shown in the **Select Target** list. |
| **Haxe target** | The Haxe target the entry compiles to. This column is for information only: the plugin works out the Haxe target from the target word in **Flags**. |
| **Flags** | The arguments passed to the tool. The first flag is the tool's target word; further flags are passed along, for example `windows -64`. |

The order of the rows is the order of the **Select Target** list. Add a row for a target the plugin does not list,
such as a console target, or for a variant with extra flags. **Restore Defaults** loads the built-in list again. If
you remove the target a build file had selected, that file falls back to the default target.

## Targets of hxml files

An hxml file's target is the first target flag in it, for example `-js` or `--hl`; in a file with several sections,
the first one in the selected section (see below). The **Target** row shows it (**JavaScript**, **HashLink**, **C++**,
...) and cannot be changed in the tool window; edit the file instead. A file with `--custom-target mytarget` shows
**Custom (mytarget)**. When the file has no target flag, the row shows **(not specified)**, and the compiler builds
for its default platform; to analyze such a file for a custom target, set the **Custom target** under its
**IDE Overrides** (see [Custom targets](Defines-and-Custom-Targets#custom-targets)).

## Sections of hxml files

An hxml file can run several compilations one after the other. `--next` starts a new compilation, and arguments
before `--each` apply to every compilation. See the Haxe manual on
[hxml files](https://haxe.org/manual/compiler-usage-hxml.html). Each compilation is a **section**:

```hxml
-cp src
-main Main
--each
-js bin/app.js
--next
-hl bin/app.hl
```

This `build.hxml` has two sections: one builds JavaScript, the other HashLink. Both use `-cp src` and `-main Main`.

The IDE can follow only one of them at a time, because each section can have its own target, defines and libraries.
For a file with two or more sections, the tool window shows a **Section** row under the build file, for example
**Section  1: build.hxml  (JavaScript) ▾**. To change it:

1. Click the section in the **Section** row, or right-click the row and choose **Select Compilation Section**.
2. Pick a section in the **Select Compilation Section** list.

Each section is listed with its number, the name of the hxml file it comes from and, in gray, its target. Sections
are often kept in separate files:

```hxml
build-js.hxml
--next
build-hl.hxml
```

Here the list shows **1: build-js.hxml** and **2: build-hl.hxml**, each followed by its target. In the first example
both sections are written in `build.hxml` itself, so they are listed as **1: build.hxml (JavaScript)** and
**2: build.hxml (HashLink)**. When a section has no target flag, its main class is shown instead. When two sections
have the same target, the output path or the main class is added to tell them apart.

Some details:

- A `--next` inside an included file does not create a new section. It stays part of the section that includes the
  file.
- A `--next` at the very end of the file, with nothing after it, does not create a section.
- By default the IDE follows the first section. The choice is remembered per file in your workspace. If you edit the
  file and the selected section disappears, the IDE goes back to the first section.
- As with targets, the module libraries under **External Libraries** follow a new section in the background.

## What your choice changes

| | Lime, OpenFL, HXP project target | NME target | hxml section |
|---|---|---|---|
| **Defines**, **Libraries** and **Build & run** in the tree | Follow the target. | Follow the target. | Follow the section. |
| Built-in actions and the **Build command** | Build for the target. | Build for the target. | Not affected: they always compile the whole file, all sections. |
| `#if` evaluation in the editor, for the files analyzed under this build file | Follows the target. | Follows the target. | Follows the section. |
| Module libraries under **External Libraries** | Follow the target. | Follow the target. | Follow the section. |
| Compiler-backed features (completion, diagnostics) | Follow the target. | Follow the target. | Follow the section. |

A few more effects:

- **Build & run** launches the output of the selected target or section. For an hxml file, its build step still
  compiles the whole file.
- Unit test runs of an hxml tests build file compile and run only the selected section. See [Unit Tests](Unit-Tests).
- Custom actions of a Lime, OpenFL, NME or HXP project file can insert the selected target's tool word with
  `${target}`. **Duplicate Action…** writes the target that way and keeps extra flags such as `-64` in the copy. See
  [Building and Running](Building-and-Running#custom-actions).

Related pages: [Build Files](Build-Files) (the active build file),
[Defines and Custom Targets](Defines-and-Custom-Targets), [Conditional Compilation](Conditional-Compilation).
