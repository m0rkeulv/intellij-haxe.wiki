Haxe libraries are installed and managed by [haxelib](https://lib.haxe.org/documentation/). Your build files say which
libraries a project uses: `-lib` lines in an hxml file, `<haxelib>` elements in a Lime, OpenFL or NME project file. The
plugin reads that list, asks haxelib where each library lives and adds the libraries to the project, so completion,
navigation and inspections work across library code. This page explains how that works, how to install missing
libraries, how to use the Haxelib Explorer, and how git pins, local repositories and dev libraries fit in.

## How build-file libraries become IDE libraries

For every module, the plugin collects the libraries of one build file:

1. The [active build file](Build-Files#the-active-build-file), when it belongs to the module.
2. Otherwise, the build file of the module's [build command](Building-and-Running#the-build-command).
3. Otherwise, all build files of the module together.

The libraries of the module's [tests build files](Build-Files#tests-build-files) are always added as well, because the
module's source folders also hold the test sources.

For each library, the plugin runs `haxelib path` with the module's Haxe SDK. The output also lists every library that
library depends on. Each library in that output becomes one entry under **External Libraries** in the **Project** view.

Some details depend on the build file:

| Build file | Which libraries count |
|---|---|
| hxml | The `-lib` lines, including those in referenced hxml files. For a file with several `--next` sections, only the [selected section](Targets-and-Sections) counts. |
| Lime or OpenFL | The project is evaluated for the [selected target](Targets-and-Sections), so a `<haxelib>` with an `if` or `unless` condition only counts when the condition holds. |
| NME | The `<haxelib>` elements. |
| HXP | Modules with `.hxp` files also get the `hxp` and `lime` libraries, so the build scripts themselves get completion. |

A library pinned to a release version, such as `-lib mylib:1.2.0` or `<haxelib name="mylib" version="1.2.0" />`, is
resolved at that version. Without a version, haxelib's current version of the library is used.

### What the entries look like

Each entry is named `haxelib: <library> <version>`. A library that haxelib serves from a git (or Mercurial) checkout
gets a `[git]` marker:

```text
External Libraries
├── haxelib: mydep 2.1.0
└── haxelib: mylib 1.0.0 [git]
```

The plugin only manages entries whose names start with `haxelib: `. Libraries you add to a module yourself keep their
own names and are left alone.

### When the list is refreshed

The library list is saved with the project. The plugin resolves it again when:

- you open the project for the first time, or trust a project that was not trusted;
- you click **Reload Haxe Project** in the toolbar of the **Haxe** tool window, or the IDE reloads the project after a
  build file changed (see [Build Files](Build-Files#when-a-build-file-changes));
- you change a module's SDK (in its **IDE environment** node, in **Configure Environment…**, or from the SDK banner in
  the editor), or the default **Haxe SDK:** under **Settings | Build, Execution, Deployment | Build Tools | Haxe**; the
  libraries are then looked up with the new SDK's haxelib;
- you choose **Set as Active Build File**, **Mark as Tests Build File**, **Unmark as Tests Build File** or **Reload**
  on a build file;
- you install, remove or switch libraries from the **Haxe** tool window or the Haxelib Explorer.

> [!TIP]
> If **External Libraries** looks out of date, for example after you ran haxelib in a terminal or selected another
> target or section, click **Reload Haxe Project**.

## Which haxelib the plugin uses

The plugin runs haxelib in several places. They do not all pick the executable the same way:

| What | haxelib executable | Runs in |
|---|---|---|
| Resolving **External Libraries** | The one configured on the module's Haxe SDK (**Haxelib executable:** in the SDK settings) | The project folder |
| Marking libraries as missing in the **Haxe** tool window | The one configured on the project's default Haxe SDK | The project folder |
| Browsing in the Haxelib Explorer | The one configured on the Haxe SDK of the first module that has one | That module's folder |
| Installing from the **Haxe** tool window or the Haxelib Explorer | **Haxelib executable:** under **Build Tools \| Haxe** when set, otherwise the `haxelib` in the default Haxe SDK's folder, otherwise `haxelib` from the `PATH` | The project folder |
| The built-in actions of Lime, OpenFL, NME and HXP files, and [tools](Tools) | **Haxelib executable:** under **Build Tools \| Haxe** when set, otherwise the `haxelib` in the module SDK's folder, otherwise `haxelib` from the `PATH` | The build file's or module's folder |

The module's Haxe SDK is the one in its **IDE environment** node, or the project default from **Build Tools | Haxe**.
See [Installation](Installation) for setting up the SDK.

> [!IMPORTANT]
> Leave **Haxelib executable:** under **Build Tools | Haxe** empty unless you need a different haxelib. If you set it,
> make sure it uses the same library repository as the SDK's haxelib. Otherwise libraries you install through the IDE
> can end up where the library lookup does not see them.

## Missing libraries

In the **Haxe** tool window, every build file has a **Libraries** group listing the libraries it uses. For an hxml
file these are the libraries it declares; for a Lime or OpenFL file the list also includes the libraries other
libraries pull in. Each row shows the library name and a version: the pinned one, or otherwise haxelib's current
version.

A library that is not installed is shown in red:

- **(missing)**: no version of the library is installed.
- **(version not installed)**: the library is installed, but not the version the build file pins.

To install a single library, right-click its red row and choose **Install '*name*' Using Haxelib**. To install every
missing library of a build file:

1. Right-click the build file's **Libraries** group (or any red library in it).
2. Choose **Install All Missing Libraries**.

The installs run in the background. A notification reports what was installed or what failed, and after a successful
install the library list is resolved again.

Installing a pinned version does not change which version is current for your other projects: the plugin installs the
version and then restores haxelib's previous current version. A git pin is installed from its repository; see the next
section.

## Git version pins

In an hxml file you can pin a library to a git repository, with an optional branch, tag or commit after `#`:

```hxml
-lib mylib:git:https://example.com/libowner/mylib.git#main
```

This is haxelib's own syntax; see the [haxelib documentation](https://lib.haxe.org/documentation/per-project-setup/).
The plugin understands this form:

- The **Libraries** group shows the pin as `mylib : git#main`. A commit hash is shortened to its first 10 characters,
  and the row's tooltip shows the repository URL.
- **Install '*name*' Using Haxelib** runs `haxelib git` with the URL and the branch, tag or commit, and makes that
  checkout the library's current version.
- haxelib records a git checkout simply as version `git`, so **External Libraries** shows the entry with a `[git]`
  marker and the version from the checkout's `haxelib.json`.

> [!NOTE]
> The plugin does not check which branch or commit the installed checkout is on. Any installed git checkout of the
> library counts as installed. To switch to another branch, tag or commit, use **Install from Git Repository…** in
> the Haxelib Explorer.

## The Haxelib Explorer

The Haxelib Explorer lets you browse the haxelib catalog, see which libraries and versions are installed, read their
documentation, and install or remove them.

Open it in one of these ways:

- Choose **View | Tool Windows | Haxelib**. The explorer is the **Explorer** tab.
- In the **Haxe** tool window, right-click a library and choose **Show in Haxelib Explorer**. The explorer opens with
  that library, and the pinned or current version, selected.

The explorer works through the haxelib of the first module that has a Haxe SDK. Without one, it shows
**No Haxe SDK configured - the explorer browses through the SDK's haxelib**.

### Finding libraries

The left side holds a search field and the library tree. Installed libraries come first. Each library shows its
current version; the version is orange when a newer release exists. Expand a library to see its versions: installed
versions have a check mark, the current one is bold, and releases show their date and release note. A git checkout
shows the branch and commit it is on.

A strip of toggle buttons next to the tree filters the list. The first four choose which kinds of versions are shown
(all four are on by default); a library stays in the list while at least one of its versions is shown. The last two
narrow the list further.

| Filter | Effect |
|---|---|
| **Show installed** | Show installed release versions. |
| **Show not installed** | Show versions that are not installed, including libraries you have not installed at all. |
| **Show dev** | Show dev versions (see [Dev libraries](#dev-libraries)). |
| **Show git** | Show git checkouts. |
| **Only with updates** | Keep only installed libraries whose latest release is not installed. Libraries with a dev directory or a git checkout are left out. |
| **Only behind latest** | Keep only libraries whose current version is older than the latest release. |

**Refresh the catalog and installed state** in the toolbar reloads everything from haxelib and lib.haxe.org.

### Library details

The right side shows the selected library. The **Overview** tab lists the latest version, license, owner and website
from lib.haxe.org, the installed versions, the dev path or git checkout if there is one, and the release history. When
you are offline, or the library is not on lib.haxe.org, it says so instead.

For an installed version, further tabs show its README, CHANGELOG and LICENSE files, when it has them.

### Installing, switching and removing

Right-click a library or one of its versions:

| Action | Where | What it does |
|---|---|---|
| **Install and Set as Current** | A version that is not installed | Installs the version and makes it current. |
| **Install *name version*** | A version that is not installed | Installs the version and keeps the current one. |
| **Set as Current Version** | An installed version | Makes it current (`haxelib set`). A dev directory is cleared too, because it would override the choice. |
| **Remove This Version** | An installed version | Removes it after confirmation. If it is the current version, the newest other release becomes current first. |
| **Install Latest Version** | A library that is not installed | Installs the latest release. |
| **Remove Library** | An installed library | Removes the library with all its versions. |
| **Set Development Directory…** | Any library | Points the library at a folder of yours (`haxelib dev`). |
| **Remove Development Directory** | A library with a dev directory | Removes the dev pointer. |
| **Install from Git Repository…** | Any library | Asks for a **Repository URL:** and an optional **Branch, tag or commit (optional):**, then runs `haxelib git`. |

Installed versions also offer to open their folder in your file manager or in a terminal.

**Add Library…** (the **+** button in the toolbar) registers a library that is not on lib.haxe.org. Enter the
**Library name:**, then choose either **Development directory:** (a folder on your disk) or **Git repository URL:**
with an optional branch, tag or commit.

After each change, the explorer refreshes and **External Libraries** is resolved again.

## Local repositories and dev libraries

### Project-local repository

By default haxelib installs libraries into one global repository. A local repository is a `.haxelib` folder that
haxelib uses instead, so a project can keep its own library versions. You create one with `haxelib newrepo`, and the
new-project wizard can create one for you (**Haxelib repository:** **Local (.haxelib)**, see
[Your First Project](Your-First-Project)). Since haxelib 4.0, haxelib looks for a `.haxelib` folder in the current
folder and its parent folders. See the [haxelib documentation](https://lib.haxe.org/documentation/using-haxelib/) for
the commands.

The plugin resolves and installs libraries from the project folder. Put the `.haxelib` folder in the project's root
folder, and the library lookup, the installs from the IDE and your builds all use it.

> [!TIP]
> The wizard excludes the `.haxelib` folder from the module, so the installed libraries are not treated as part of your
> project. If you create the folder yourself, right-click it and choose **Mark Directory as | Excluded**.

### Dev libraries

A dev library is a library that haxelib loads from a folder of your choice instead of an installed version. This is
the usual way to work on a library and a project that uses it at the same time. Set it with
`haxelib dev mylib path/to/mylib`, or with **Set Development Directory…** in the Haxelib Explorer.

While a dev directory is set, `haxelib path` returns your folder, so the library's **External Libraries** entry points
at it and your edits are visible right away. In the **Haxe** tool window the library's version shows as `dev`, unless
the build file pins a version. Remove the pointer with `haxelib dev mylib` or **Remove Development Directory**.

## Library names in build files

When you edit a build file, completion suggests library names after `-lib` in hxml files, and in the `name` attribute
of `<haxelib>` in Lime, OpenFL and NME files. After `mylib:` in hxml, or in the `version` attribute, it suggests the
library's versions.
