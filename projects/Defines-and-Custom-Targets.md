The IDE evaluates `#if` blocks and picks target-specific module files based on a set of defines. This page explains
where those defines come from, how you add, change or remove defines for the IDE without touching your build files,
how to set a custom target, and how files named `Module.<target>.hx` are chosen.

How the editor shows active and inactive `#if` branches is covered in
[Conditional Compilation](Conditional-Compilation).

## Where the defines come from

The IDE builds one set of defines for the whole project, from the active build file (see
[Build Files](Build-Files#the-active-build-file)):

1. The defines the active build file sets for its selected target or section: `-D` lines in hxml, the evaluated
   defines of a Lime, OpenFL or HXP project, the declared defines of an NME project.
2. The defines the Haxe compiler sets for that target, for example `js` for JavaScript, or `cpp` and `sys` for C++.
   The IDE does not add these for an NME project.
3. `haxe_ver` and `haxe`, plus `haxe4` and similar flags. They follow the module's language level or its SDK's
   version, depending on **Use language level for conditional compilation (haxe_ver)** in
   **Settings | Build, Execution, Deployment | Compiler | Haxe Compiler**.
4. `hl_ver`, read from the SDK's standard library, unless the build file sets it.
5. The custom target, if one is set (see [Custom targets](#custom-targets)).
6. The define overrides of the module that contains the active build file (see below).

The **Defines** group under a build file in the **Haxe** tool window lists only the first kind. If no build file is
active, none of the above applies, so make sure your project has one.

## Define overrides

A define override adds, changes or removes one define, for the IDE only. Overrides are part of a module's
**IDE environment** in the **Haxe** tool window. Use them to read and edit code as it would look in another
configuration, without editing the build file.

> [!IMPORTANT]
> Define overrides are never added to build commands. Building, running and testing use only your build files.

Overrides apply in two places:

- **The editor's own analysis**, such as `#if` evaluation, highlighting and resolve, uses the overrides of the module
  that contains the active build file. Overrides of other modules have no effect there.
- **Compiler-backed features**, such as compiler diagnostics and completion, send a module's overrides along with its
  build configuration, so the compiler sees the same `#if` branches as the editor. See
  [Compilation Server](Compilation-Server).

Each override has one of three actions:

| Action | Effect |
|---|---|
| **Add** | Defines a name that the active build file does not set, with the value you give. |
| **Override** | Gives a define that the active build file sets a different value. |
| **Remove** | Removes the define, typically one that the build file sets. |

**Add** and **Override** are the same kind of entry; the IDE shows whichever applies to the active build file. An
entry without a value defines a flag with the value `1`, the same as `-D name` on the command line.

### Managing overrides in the tool window

The overrides are listed under **IDE environment | Define overrides**:

- A define shows as `name = value`. If the active build file sets the same define, the row adds
  **(overrides build file)**.
- A **Remove** entry shows the name struck through, followed by **Remove**.

To change them:

1. To add a define, right-click **IDE environment** or **Define overrides** and choose **Add Define…**. In the
   **Haxe Define** dialog, enter `name` or `name=value`. The name must not be empty or contain spaces.
2. To change one, right-click it and choose **Edit Define…**.
3. To delete one, right-click it and choose **Remove Define**, or select it and press Delete.

**Add Define…** always adds or overrides. To remove a define that the build file sets, use the
**Configure Environment** dialog or the **Undefine flag** quick fix below.

You can also toggle a define from the editor: on a flag inside an `#if` condition, the **Define flag '*name*'** and
**Undefine flag '*name*'** quick fixes add or remove an override in the module that contains the active build file.
They are offered only while a build file is active. See [Conditional Compilation](Conditional-Compilation).

### The Configure Environment dialog

Right-click **IDE environment**, or any row under it, and choose **Configure Environment…**. The
**Configure Environment: *module*** dialog edits the module's SDK, define overrides and custom target:

| Field | What it sets |
|---|---|
| **Haxe SDK:** | The module's Haxe SDK. **Project default** uses the SDK from **Settings \| Build, Execution, Deployment \| Build Tools \| Haxe**. |
| Defines table | One row per override, with the columns **Name**, **Value** and **Action** (**Add**, **Override** or **Remove**). Use the table's toolbar to add and delete rows. A **Remove** row has no value. Rows without a name are dropped. |
| **Custom target:** | The module's custom target; leave empty for none. |

Click **OK** to save. The environment is saved with the project.

## Custom targets

Newer Haxe versions can compile for a target that is not built into the compiler, with the `--custom-target` flag.
Haxe 4.3 does not have this flag. For such a target, the IDE does what the compiler does:

- defines `custom_target`;
- sets `target.name` to the target's name, so you test for it with `#if (target.name == "mytarget")`. The name itself
  is not defined as a flag, so `#if mytarget` stays false;
- uses module files named after the target, such as `Socket.mytarget.hx` (see below).

The IDE learns about a custom target in two ways:

- From the build file: an hxml line `--custom-target mytarget` (or `--custom-target mytarget=path`).
- From the **Custom target** row under **IDE environment**: click it and enter the name in the **Custom Target**
  dialog, or use the **Custom target:** field of **Configure Environment…**. Leave it empty to clear it.

The **Custom target** setting wins over a custom target in the build file. It affects only the editor's own analysis,
and only for the module that contains the active build file. It is not passed to build commands and, unlike define
overrides, not to compiler-backed features either. To build for a custom target, put `--custom-target` in the build
file.

Use a name that starts with a lowercase letter or `_` and contains only letters, digits and `_`. Only such names can
match module file names; the **Custom Target** dialog rejects other names.

## Target-specific module files

Since Haxe 4.0, a module can have target-specific versions: when the compiler finds `<Module>.hx`, it uses
`<Module>.<target>.hx` from the same folder instead, if that file exists. See the Haxe manual on
[target-specific files](https://haxe.org/manual/lf-target-specific-files.html).

The IDE follows the same rules:

- A file such as `Socket.js.hx` always declares the module `Socket`, never `Socket.js`, whichever target is selected.
  Imports and type references are written the same way for every target.
- The variant is **active** when its suffix is the platform name of the current target, that is, when the IDE's
  defines contain it (`js`, `hl`, `cpp`, `neko`, `python`, `lua`, `php`, ...), or when `target.name` equals the
  suffix, as it does for a custom target.
- An active variant is used instead of the plain file. Otherwise the plain file is used. If there is no plain file, the
  IDE still uses the variant, so references resolve; the compiler, however, requires the plain file.
- Resolve, navigation and completion all follow the active variant, so you always work with the file the compiler
  would use.

Because the defines come from the active build file, switching the active build file, its target or its section
switches the variants too.

### Example

```text
src/
└── net/
    ├── Socket.hx       used for every other target
    ├── Socket.js.hx    used for JavaScript
    └── Socket.hl.hx    used for HashLink
```

Each file declares the same class:

```haxe
// src/net/Socket.js.hx
package net;

class Socket {
	public function new() {}

	public function send(data:String):Void {
		// JavaScript implementation
	}
}
```

Code that uses it does not change:

```haxe
// src/Main.hx
import net.Socket;

class Main {
	static function main() {
		new Socket().send("hello");
	}
}
```

With an active `build.hxml` that contains `-js bin/app.js`, **Go to Declaration** on `Socket` in `Main.hx` opens
`Socket.js.hx`. Change the build to `-hl bin/app.hl` and it opens `Socket.hl.hx`; with `-neko bin/app.n` it opens
`Socket.hx`. For a custom target named `mytarget`, the variant file would be `Socket.mytarget.hx`.

Related pages: [Build Files](Build-Files), [Targets and Sections](Targets-and-Sections),
[The Haxe Tool Window](The-Haxe-Tool-Window#ide-environment).
