In version 2.0 your build files are the configuration of the project. The plugin reads them to know your targets,
defines, libraries and source folders, and runs them to build. This page lists the build files the plugin supports,
how it finds them, and how you add, hide, activate and reload them.

You manage build files in the **Build files** group of the **Haxe** tool window; see
[The Haxe Tool Window](The-Haxe-Tool-Window).

## Supported build files

| Kind | File | How the plugin recognizes it | Built with |
|---|---|---|---|
| hxml | `*.hxml` | Every file with the `.hxml` extension. | `haxe build.hxml` |
| Lime | `*.xml`, usually `project.xml` | The file has a `<project>` element and at least one `<haxelib>` or `<source>` element. | `haxelib run lime <action> project.xml <target>` |
| OpenFL | `*.xml`, usually `project.xml` | Like Lime, and one of the `<haxelib>` elements is `<haxelib name="openfl" />`. | `haxelib run openfl <action> project.xml <target>` |
| NME | `*.nmml`, usually `project.nmml` | The same content check as Lime, in a file with the `.nmml` extension. | `haxelib run nme <action> project.nmml <target>` |
| HXP project (Beta) | `*.hxp` | A Haxe script with a class that extends `HXProject`. It is treated like a Lime project. | `haxelib run lime <action> project.hxp <target>` |
| HXP script (Beta) | `*.hxp` | Any other `.hxp` file. | `haxelib run hxp build.hxp` |

> [!NOTE]
> **Beta.** HXP support works and is supported, but may still change.

Lime also accepts project files with the `.lime` extension. The plugin does not recognize those; use a `.xml` or
`.hxp` file instead. A `.nmml` file is always treated as an NME project and built with the `nme` tool.

### hxml

An hxml file holds compiler arguments, one per line. The plugin reads the target flag (for example `-js` or `-hl`),
`-D` defines, `-lib` libraries and `-cp` class paths. Lines that name another hxml file are read too, so arguments in
an included file count. See the Haxe manual on [hxml files](https://haxe.org/manual/compiler-usage-hxml.html).

```hxml
-cp src
-main Main
-lib mylib
-D analyzer-optimize
-hl bin/app.hl
```

An hxml file can chain several compilations with `--next`. The plugin then lets you pick which one it follows; see
[Targets and Sections](Targets-and-Sections).

### Lime and OpenFL

A Lime or OpenFL project file describes the app, its sources and its libraries in XML. See the Lime documentation on
the [project XML format](https://lime.openfl.org/docs/project-files/xml-format/).

```xml
<?xml version="1.0" encoding="utf-8"?>
<project>
	<meta title="My App" package="com.example.myapp" version="1.0.0" />
	<app main="Main" path="Export" file="MyApp" />
	<source path="src" />
	<haxelib name="openfl" />
</project>
```

You pick the target (HTML5, Windows, HashLink, ...) in the tool window; see
[Targets and Sections](Targets-and-Sections).

### NME

NME project files use the `.nmml` extension and a format similar to Lime's. The plugin runs the
[NME](https://github.com/haxenme/nme) tool through haxelib, so the `nme` library must be installed.

### HXP

An HXP file is Haxe code that the [hxp](https://github.com/openfl/hxp) tool runs. The plugin distinguishes two kinds:

- **HXP project**: a Lime project written in Haxe instead of XML. Its class extends `HXProject`, as described in the
  Lime documentation on the [HXP format](https://lime.openfl.org/docs/project-files/hxp-format/). It gets Lime's
  targets and actions.

  ```haxe
  import hxp.*;
  import lime.tools.*;

  class Project extends HXProject {
  	public function new() {
  		super();
  		sources.push("src");
  		haxelibs.push(new Haxelib("lime"));
  	}
  }
  ```

- **HXP script**: any other `.hxp` file. The plugin cannot know what such a script builds, so it has no target, no
  defines and no libraries in the tree. It has one action, `build`, which runs the script.

Modules that contain `.hxp` files get the `hxp` and `lime` libraries attached, so the scripts themselves have
completion.

## Where the plugin looks for build files

The plugin looks at the top level of each module's root folder, and at the top level of the project directory. It
does not look into subfolders, so files generated into an output folder (such as OpenFL's `Export` folder) never show
up by accident.

A build file in a subfolder must be added by hand.

## Adding a build file by hand

Use one of these:

- In the **Haxe** tool window, right-click the **Build files** group (or a build file) and choose
  **Add Build File…**. Select the file in the **Select Haxe Build File** dialog.
- In the **Project** view, right-click the file and choose **Add as Haxe Build File**. If the project has several
  modules, pick the module in the **Add Build File to Module** list.

The file must be one of the supported kinds above. If it is not, **Add Build File…** shows an error that it is not
recognized as a Haxe build file, and the **Project** view does not offer **Add as Haxe Build File** for it.

After adding the file, the plugin may ask **Configure Folders from Build File**: it offers to mark the file's class
path folders as source folders and its output folders as excluded. It asks only when some of those class path folders
are not source folders yet. Then it reloads the project, so the file's libraries are attached.

## Hiding and removing build files

Right-click a build file and choose:

- **Remove Build File** for a file you added by hand. It disappears from the tool window.
- **Hide Build File** for a file the plugin found by itself. It stays hidden until you add it again with
  **Add Build File…**.

Both ask for confirmation. The file on disk is never deleted. Pressing Delete does the same for the selected build
file, and so does the toolbar's **Remove Module** button, which turns into **Remove Build File** or
**Hide Build File** while a build file is selected.

## The active build file

The IDE keeps one view of each source file, so it can follow only one build configuration at a time for conditional
compilation. That configuration comes from the **active build file**. There is at most one active build file in the
whole project; it is shown in bold with the **(Active)** marker.

- If the project has exactly one build file, it is active automatically.
- If it has several, choose one: right-click it and choose **Set as Active Build File**. Until you do, no build file
  is active and code analysis does not use any build file's defines.

The active build file decides:

- which defines `#if` blocks are evaluated against, and which target-specific module files are used. See
  [Conditional Compilation](Conditional-Compilation) and [Defines and Custom Targets](Defines-and-Custom-Targets).
- which libraries the module that contains it uses.
- which build configuration compiler-backed features use for that module. See
  [Compilation Server](Compilation-Server).

For libraries and compiler-backed features, a module that does not contain the active build file uses the build file
of its **Build command** instead. Your choice of active build file is saved with the project.

## How Lime, OpenFL, NME and HXP files are read

hxml files are plain lists of arguments, so the plugin reads them directly. The other kinds can contain conditions
(`if` and `unless` attributes, or Haxe code), and their result depends on the selected target. The plugin evaluates
them in the background, once per file and target:

| Kind | How the plugin evaluates it | What you need |
|---|---|---|
| Lime, OpenFL (`.xml`) | With a small evaluator that ships with the plugin and runs on the IDE's own Java runtime. If it fails, the plugin falls back to `haxelib run lime display` (or `openfl display`). | haxelib, and the project's libraries installed, for complete results. The fallback needs the `lime` (or `openfl`) library. |
| HXP project (`.hxp`) | The same evaluator runs the script. | Haxe, and the `lime` and `hxp` libraries installed. |
| NME (`.nmml`) | `haxelib run nme prepare` into a temporary folder, so your project folder is not touched. | The `nme` library installed. |

The evaluated result includes everything the build really uses for the selected target, for example libraries pulled
in by other libraries. Until the evaluation finishes, or when it fails, the tree shows what the file declares, without
evaluating conditions. An HXP project shows no defines and libraries until then.

> [!IMPORTANT]
> Evaluating these files runs code from your project. While the project is not trusted, the plugin skips the
> evaluation and only shows what the files declare. When you trust the project, the plugin reloads it. See
> [Your First Project](Your-First-Project).

## Source folders from build files

When you open a folder that has no source folders configured yet, the plugin sets them up from the build files at the
top level of each module:

- Class path folders that exist (`-cp` in hxml, `<source>` or `<classpath>` in XML) become source folders.
- Output folders become excluded folders: the folder that contains an hxml file's output, and the `path` of the
  `<app>` element in Lime, OpenFL and NME files.

Modules that already have source folders are left alone. For a build file you add later, or a build file you mark as
a tests build file, the plugin asks first (**Configure Folders from Build File**).

## Libraries from build files

The libraries a build file declares become module libraries under **External Libraries**, so code in those libraries
resolves and completes. A module uses the libraries of the active build file if it contains it, otherwise those of the
build file of its **Build command**, plus those of its tests build files. A module that has neither uses the libraries
of all its build files.

Missing libraries are shown in red in the tool window. See [Libraries and Haxelib](Libraries-and-Haxelib) for
installing them and for how versions and git pins are handled.

## When a build file changes

The plugin watches the build files it found and the ones you added. When one of them changes, the IDE reloads the Haxe
project, the same way it does for Gradle or Maven projects. What triggers the reload is set by the
**Sync project after changes in the build scripts** option in **Settings | Build, Execution, Deployment | Build Tools**
(see the [IntelliJ IDEA documentation](https://www.jetbrains.com/help/idea/settings-build-tools.html)):

- **Any changes**: the IDE reloads after every change.
- **External changes**: the IDE reloads after changes from version control or from outside the IDE. When you edit a
  build file in the IDE, a **Sync Haxe Changes** button appears in the editor; click it to reload.

A reload saves your open files, reads the build files again, updates the module libraries and refreshes the tool
window. The IDE also runs it on its own when you open a project for the first time, so the libraries appear without a
manual reload. You can also reload by hand:

- **Reload Haxe Project** on the toolbar of the **Haxe** tool window reloads everything.
- **Reload** in the context menu of a build file reads that one file again and updates the module libraries.

## Tests build files

A tests build file builds your unit tests. The plugin compiles and runs it when you run tests, and the libraries it
declares are added to its module, so test code resolves.

A build file can be a tests build file only if it uses a supported test framework library: `utest`, `munit`, `buddy`
or `tink_unittest`. Such a file is a tests build file:

- automatically, when it is named `test.hxml` or `tests.hxml`, or lies inside a folder named `tests`;
- when you right-click it and choose **Mark as Tests Build File**.

To stop treating a file as a tests build file, right-click it and choose **Unmark as Tests Build File**. This also
works for files that were picked up automatically by their name.

A tests build file shows the **(Tests)** marker and a **Tests** group with a **Run Unit Tests** row. A module can have
several tests build files. See [Unit Tests](Unit-Tests) for running and debugging tests.

## Working directory of an hxml file

Paths in an hxml file are relative to the folder the compiler runs in. By default the plugin runs an hxml file in its
own folder. If the file sits in a subfolder but its class paths only make sense from the module's root folder, the
plugin runs it from the root folder instead. All other build files run in their own folder.

To choose the folder yourself, right-click the hxml file and choose **Set Working Directory…**. Leave the field
empty to go back to the default, which the dialog shows.
