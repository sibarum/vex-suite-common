# vex-suite-common

What the suite's applications share: for [Vexplore](../vexplore) and [Rasterware](../Pix), the sizes pictures are decoded
at, the image viewer's tree and its parts, the palette they are drawn in, and git's view of a folder; for
[MainFrame](../mainframe) and [VexelRay IDE](../text-editor-vexel-demo), a terminal. A library, not an application; each app
depends on it, so a change here is a change to all of them.

The terminal is a module of its own, `vex-suite-common-tty`, on vexelray-gui-core alone, so MainFrame and VexelRay IDE
take it without the viewer or the picture decoder.

**On v0.2:** this branch builds against the 0.2 stack. `vex-suite-common` itself (the viewer, and the update notice) is
out of the build until it is ported with the frame contract (vexelray-framework's ROADMAP, phase 8); the terminal, the
pseudo-terminal, git and update are in it.

`git/` is a module of its own, `vex-suite-common-git`, which depends on nothing. `vex-suite-common` brings it, so an
application that takes the library has it as before; VexelRay IDE's `-core`, which builds against no widget, depends on
the git module alone.

```
mvn install        # build, test, and put it in the local Maven repository, before either app builds
```

Needs the VexelRay stack and [`vexelray-codec`](../vexelray-codec) (and `imagelib-wrapper` behind it) in the local
repository first, as the apps do.

Pictures themselves are `vexelray-codec-image`'s: decoding (`Pictures`, `Decoded`, `Picture`, `Stamp`), the cache
(`Lru`), the GPU (`Textures`) and one picture on a node (`ImageView`). Both apps name its `ImageStarter`, which builds
the `Textures` and binds them to the window. What is here is what is particular to the suite.

## What is here

```
pictures/
  Sizes             the two sizes the suite decodes at: a thumbnail's, and the viewer's from the same decode.

git/                the git executable, run as a process. No GUI; module vex-suite-common-git. Blocking: callers run
                    these off the frame loop, on Gui.offload() or as a job.
  Git               runs git with pipes, never taking a lock or prompting at a terminal; a run is a Result (command,
                    exit, output) kept whole for whatever shows the user what git did. A run may be given standard input
                    (a commit's message) and a longer timeout. No git installed is not an error: every query answers
                    nothing, as it does outside a repository. Queries: status, numstat, diff, log, branches, gitDir.
                    Writes: stage, unstage, commit (its message on standard input, its hooks given
                    COMMIT_TIMEOUT), push (PUSH_TIMEOUT) and switchTo, each a whole Result; one that cannot start
                    is exit -1, not a throw.
  Status            a working tree's state: the branch, every path that is not clean, and the two questions a file
                    list asks of it, at(file) and inside(folder). Case-blind where the platform is. Each Change keeps
                    git's two letters, so a commit view can list it as staged(), unstaged() or both. Its text is
                    kept, and parse() reads it back: how a status crosses between an application's parts.
  Porcelain         reads `git status --porcelain=v2 -z --branch`. Pure, so it is tested without git.
  Numstat           lines added and removed per path, from `git diff --numstat -z`; count(file) for an untracked one,
                    and record() to write its count in git's form beside git's own. Its text crosses as Status's does.
  Diff              one file's diff in hunks and numbered lines. Its text is kept, so it crosses to another part of an
                    application as one string and parse() reads it there. An untracked file's is made here, not by git.
  Log, Commit       reads `git log -z` in one format: hash, author, time, the refs at it, subject. text() writes a
                    history back in that format and parse() reads it, so it crosses as Status does.
  Refs, Ref         reads `git for-each-ref` over local and remote branches, with upstream and ahead/behind; its
                    text() and parse() as Log's.
  Push              how a push reaches its remote: an installed key in ~/.ssh first, an HTTPS remote rewritten to
                    SSH for that one push, with BatchMode so nothing prompts; when SSH cannot reach it, HTTPS, where
                    Git Credential Manager may open its window to sign in. An SSH remote is tried as it is, then over
                    HTTPS. Pure, so it is tested without a network.

update/             updating the installed suite from inside one of its applications, through vexelray-installer.
                    No GUI. Blocking.
  Install           what the installer's record (%LOCALAPPDATA%\vexelray-installer\installs\<id>.json) says: the
                    version, the publisher, the install folder, the published manifest's URL, the executable.
                    running() is whether this process is that executable; a build from source is not, and is never
                    offered updates. processes() are the other processes running it.
  Release           the latest release in a published manifest.json: its version, notes and download size. Pure.
  Versions          which version is newer, exactly as the installer's update.ps1 decides it.
  Updates           suite() is every install of the same publisher; survey() fetches all their manifests at once.
                    handover(...) starts a hidden script that runs each closed application's update.ps1 -Yes (which
                    hash-checks everything it downloads) and starts it again if it was open, then waits for this
                    application to exit and does the same for it, on the old version if an update failed.
                    outcome() is how that went, application by application, read once. lock() keeps it to one
                    update at a time across the suite.
  SuiteUpdate       the closing before the hand-over: each other open application to be updated is asked to close,
                    one at a time, as its own close button would ask, so it can ask about unsaved changes. Nothing
                    is ever forced. While one stays open the user can show it, skip it or cancel.
  Windows           the user32 calls behind that: WM_CLOSE posted to a process's main windows, and bringing one
                    to the front.

tty/                a terminal: a program on a pseudoconsole, its output as a screen, and the screen on a node.
  Pty               a program on a pseudo-terminal (module vex-suite-common-pty, the JDK alone), started by the
                    PtyPlatform of the OS module on the class path: ConPty, a child process attached to a Windows
                    pseudoconsole through kernel32 by the foreign function API, or a Linux pty. Output is VT
                    sequences; input is keys as VT/UTF-8. Blocking: an application reads one from a source.
  Utf8Chunks        a program's output as text, chunk by chunk, a character split across two reads put back
                    together. Also in the pty module, for the source that reads one.
  Terminal          a VT/xterm screen: a grid of cells, a 10 000-line history, and the parser that edits both from
                    a program's output. Pure, so it is tested without a window. A cell keeps the colour a program
                    named (default, palette number, or 24-bit), not what it stood for. Module vex-suite-common-tty,
                    as the three below are.
  TerminalColors    what a screen draws in: the sixteen ANSI colours, the default ground and text, and the
                    selection, as paints resolved each frame. CAMPBELL (the default, dark) and LIGHT (each of the
                    sixteen at 4.5:1 on a light ground); following(dark, light) answers per look, so a screen handed
                    it once recolours what is on it when the look changes, fading with the tree.
  TerminalScreen    a widget: a Terminal drawn on a node as a cell grid, fitted to the node, with the history
                    scrolled by the wheel and a drag selecting. Talks by message, addressed by the widget: hears what
                    the program wrote (Feed) and the key map's commands on COMMANDS; publishes what goes to the
                    program (SENT: typing, a paste, the terminal's own answers), its size in cells (FITTED) and the
                    program's title (TITLED). Starting the program and writing to it are the application's.
  CellArt           box drawing, block elements and braille, drawn as rectangles so a TUI's lines meet.

view/               the viewer and its parts, on vexelray-gui.
  PictureViewer     the whole viewer tree: the picture, Previous and Next at the window's sides, and a bar over it
                    of Close, the name (Open, when the host opens), the filmstrip, Background and Keep shown, which
                    fade when the pointer rests (on them too; an open menu keeps them), and when pinned take room
                    of their own. The Auto backdrop is the picture's room (Ambience) or, behind transparency, the
                    checkerboard. Told what to show (Showing); tells
                    the application what the user did (Host). Its commands are actions on a Keymap (view.next,
                    play.toggle, ...) with keys and touchpad gestures as defaults; two fingers always pan, and zoom
                    and turn only once they plainly mean to (Manipulation). Vexplore shows it in a second window, Rasterware
                    as its whole window.
  Lens              how the picture is looked at: zoomed about the pointer, moved, turned to any angle, and held
                    where it can be seen, springing back with its momentum; following two fingers, smoothed, about
                    their point. A twist short of the lock leans the picture and springs back; past it, quarter
                    turns and the fitted size are magnets that pull and hold it while the fingers are down, so what
                    it shows is what letting go does. Pure, tested without a window.
  Manipulation      two fingers on the touchpad, from their raw contacts: always a pan, joined by a zoom once the
                    spread changes by half the travel, catching up as it joins; the twist always, free past 30° (at
                    once, on a picture already askew).
  Sharpen           at rest, the part on screen made again from the file's full-size pixels at exactly the size it
                    is drawn, and laid over the picture. While it moves, the picture is drawn as it was.
  Filmstrip         the neighbours' thumbnails, gliding one square along on a step.
  Tile              the viewer's controls: one square size, an icon alone, its word the accessible name. The icons
                    are vexelray-gui-icons' Icon atlas, tinted and lit with the tile's state.
  Choice            one of a few, as a row of words: the Settings menu's filters.
  SuiteLook         the palette both apps wear, and the tokens the parts above draw with.
  SuiteType         the faces and sizes the parts above draw with.
  UpdateNotice      the word about updates, floating in the window's top right: "Rasterware 0.2.0 is available" (or
                    "3 updates are available") with Update and restart and Later; which application it is closing,
                    and Show, Skip and Cancel when one stays open; after an update, whether each one took. Silent
                    otherwise, offline too.
```

## Updates

Each application, when it is the installed copy, makes an `UpdateNotice` from `Updates.of(Apps.registryDir(), id)`,
appends it to its root and starts it: Rasterware in `Recipes.updates`, reopening the picture shown; Vexplore in
`Recipes.updates`, reopening the folder. The check is one GET of each suite member's manifest each start, in
parallel, so either application offers every update the suite has, its own or not. Updating closes the other open
applications that are being updated (each may ask about unsaved changes first; one that stays open can be skipped),
updates them and opens them again with nothing open, then does the same for this one if it is being updated; if it
is not, it stays open and reports. Applications that were not open, or have no update, are left alone. To see it without
publishing anything, point `INSTALL_REGISTRY_DIR` at a folder holding a record whose command is the `java.exe` that
`exec:exec` runs, whose `manifestUrl` is a manifest on a local server (`jwebserver`) naming a higher `latest`, and whose
`installDir` has an `update.ps1` of your own. Drive it by `--port`, not `--launch`: ottermate stops the launched process
tree when the application exits, and that tree includes the updater it handed over to.

What stays in each application is what is different about it: Vexplore's viewer is a second window that steps by
moving the explorer's selection, and its dock's preview ladder has text and bytes below the picture; Rasterware's is the
main window over a document of its own (a folder, its images, the one shown).

## Landmarks

`PictureViewer` names its parts for automation scripts with a prefix the application chooses: `name`, `info`,
`count`, `close`, `open`, `previous`, `next`, `background`, `keep`, `backdrop.auto`, `backdrop.dark` and the other backdrops. Rasterware uses no
prefix; Vexplore uses `viewer.`, and its viewer is reached with `ottermate --window viewer`.

## Application icons

The suite's icons are drawn on the design canvas; each application keeps its SVGs in `src/main/rc/` and links an
`.ico` into its executable. An application whose pom gives a drawing an `<icon>` in `vexelray-gui-icons-maven-plugin`'s
`pair` goal has that `.ico` made at build time and commits none (Pix does, for every icon it has). For an `.ico` that is
still committed, `tools/Ico.java` renders one SVG at every size Windows asks for (16 to 256 px, each from the vector)
and packs them, as PNGs, into an `.ico`. It is not part of the build; run it when such an icon changes:

```
RC=../vexelray-sim-physics/vexelray-sim-rigid/vexelray-sim-rigid-demo/src/main/rc
java --enable-native-access=ALL-UNNAMED \
     -cp ~/.m2/repository/sibarum/imagelib/imagelib-wrapper/0.1.4-SNAPSHOT/imagelib-wrapper-0.1.4-SNAPSHOT.jar \
     tools/Ico.java $RC/rigid-sim.svg $RC/rigid-sim.ico
```

An icon redrawn for the small sizes names those drawings after the output, as `<side>=<svg>`; each size up to that
side comes from the smallest one covering it. The background icons are made so, their rim having eight heavier dashes
at 24 and 16 px:

```
java ... tools/Ico.java $RC/rigid-sim-background.svg $RC/rigid-sim-background.ico \
     16=$RC/rigid-sim-background-16.svg 24=$RC/rigid-sim-background-24.svg
```

Art shown larger than an icon goes past the `.ico`'s 256 px. `tools/Png.java` renders one SVG as a PNG at each side
named, `{side}` in the output name standing for it; it uses `Ico`'s encoder, so it runs from `tools/` beside it.

The framework's About window no longer draws its marks from PNGs: each is an art pair (a distance field and its colour)
that the build bakes from the SVG with `vexelray-gui-icons-maven-plugin`'s `pair` goal. The VexelRay mark's is configured
in `vexelray-framework-shell`'s pom, from `src/main/rc/vexelray-logo.svg`, and an application's in its own pom, from the
drawing its `.ico` is made from (see `vexelray-gui-icons`' README).
