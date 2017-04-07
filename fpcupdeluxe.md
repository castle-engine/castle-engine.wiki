*fpcupdeluxe* is a powerful GUI program that installs [FPC](http://freepascal.org/) and [Lazarus](https://www.lazarus-ide.org/).

<a href="https://castle-engine.sourceforge.io/wp/wp-content/uploads/2017/04/fpcupdeluxe_cge.png">
<img align="right" src="https://castle-engine.sourceforge.io/wp/wp-content/uploads/2017/04/fpcupdeluxe_cge-200x118.png" alt="fpcupdeluxe GUI"></a>

  * [Features](#features)
  * [Usage instructions](#usage-instructions)
  * [Running FPC / Lazarus](#running-fpc--lazarus)
  * [Putting FPC on $PATH](#putting-fpc-on-path)
  * [Installing Castle Game Engine using fpcupdeluxe](#installing-castle-game-engine-using-fpcupdeluxe)
  * [Cross-compilation to Android](#cross-compilation-to-android)
  * [More information about fpcupdeluxe](#more-information-about-fpcupdeluxe)
  * [Troubleshooting](#troubleshooting)

# Features

- *fpcupdeluxe* easily installs various versions of FPC (stable, trunk, [NewPascal](http://newpascal.org/)...) and Lazarus.
- With cross-compilers (e.g. to compile from desktop to [[Android|Android]] or [[iOS|iOS]]).
- With various 3rd-party open-source libraries.
- The installed FPC/Lazarus environment is separated. This means that you can have several environments (e.g. one for FPC trunk, one for FPC stable).
- Underneath, most of the stuff is usually downloaded from sources (SVN or GIT) and compiled on your system, but it's completely automated. You just point to what you want, click "install", and enjoy a working FPC/Lazarus installation after a short time:)

Note that the *fpcupdeluxe* (and related *fpcup*) is not connected to the *Castle Game Engine* in any way. You can install FPC/Lazarus in any way you like for the *Castle Game Engine* to work. But it's really a great tool to manage your FPC/Lazarus installation, and after playing around with it a bit I (Michalis) grew to respect it a lot.

# Usage instructions

- Download from https://github.com/newpascal/fpcupdeluxe/releases/latest .
- Run.
- Select "Default" FPC version, "Default" Lazarus version.
- Press big button "Install/update FPC+Laz" in bottom-left.

That's it!

# Running FPC / Lazarus

After installation with default paths:

- To run Lazarus, use the shortcut *Lazarus_fpcupdeluxe* created on your desktop. 

    Or the `Lazarus_fpcupdeluxe` shell script (it's placed in `$HOME` by default, you can just move it anywhere, or even delete it).
- Your FPC is inside:
  - `$HOME/fpcupdeluxe/fpc/` on Unix.
  - `C:\fpcupdeluxe\fpc\` on Windows.
- To run command-line FPC:
  - Run `$HOME/fpcupdeluxe/fpc/bin/<os-cpu>/fpc.sh` on Unix. (Note `fpc.sh`, not just `fpc`).
  - Run `C:\fpcupdeluxe\fpc\bin\<os-cpu>\fpc.exe` on Windows.
- Your FPC configuration (for various purposes, some day you may want to edit/add something there) is inside:
  - `$HOME/fpcupdeluxe/fpc/bin/<os-cpu>/fpc.cfg` on Unix.
  - `C:\fpcupdeluxe\fpc\bin\<os-cpu>\fpc.cfg` on Windows.

# Putting FPC on $PATH

To use command-line FPC:

- On Windows, it's inside `C:\fpcupdeluxe\fpc\bin\<os-cpu>\fpc.exe` . Where `<os-cpu>` is e.g. `i386-win32` for 32-bit compiler (often used even on 64-bit Windows).

    If you want to have this FPC present on your `$PATH`, just add `C:\fpcupdeluxe\fpc\bin\<os-cpu>\` to your `$PATH`.  (Google *"how to modify path in windows"* if you don't know what is "`$PATH`".)

- On Unix, to run the compiler from the command-line, use the script `$HOME/fpcupdeluxe/fpc/bin/xxx/fpc.sh` .

    If you want to have the `fpc` present on your `$PATH`, you can symlink this, e.g.

    ~~~~
    sudo cd /usr/local/bin/
    sudo ln -s $HOME/fpcupdeluxe/fpc/bin/<os-cpu>/fpc.sh fpc
    ~~~~

    You can also do it more manually:

    - Add the directory with all FPC binaries on $PATH:

        ~~~~
        export PATH=$PATH:$HOME/fpcupdeluxe/fpc/bin/<os-cpu>/
        ~~~~

    - To make "fpc" execute OK, create a `$HOME/.fpc.cfg`, containing:

        ~~~~
        #INCLUDE <full-home-path>/fpcupdeluxe/fpc/bin/<os-cpu>/fpc.cfg
        ~~~~

        (Be sure to replace `<os-cpu>` and `<full-home-path>` with good values, to make them actually existing directories on your system.) This is necessary, otherwise `fpc` would not find it's configuration file, and would not know the location of it's standard units (`System`, `SysUtils`...).

For the sake of the [[Castle Game Engine build tool|Build-Tool]], we need the `fpc` to be available on `$PATH` to run the FPC compiler. Any approach described above is good. Go ahead, compile and install the CGE [[build tool|https://github.com/castle-engine/castle-engine/wiki/Build-Tool]] now, and compile some CGE examples!

# Installing Castle Game Engine using fpcupdeluxe

*fpcupdeluxe* can also install various 3rd party libraries, including CGE.

It takes CGE sources from SVN trunk (which equals GitHub master, which equals *unstable* bleeding-edge version), and installs the CGE packages in Lazarus. This allows to use CGE packages (and, through them, `CastleXxx` units) in your own programs immediately. (I submitted a pull request https://github.com/newpascal/fpcupdeluxe/pull/11 to get our code straight from GitHub.)

The engine code is inside `<fpcupdeluxe>/ccr/castle_game_engine/` . In particular, the numerous engine examples are inside the `examples/` subdirectory there. The tools are in the `tools/` subdirectory.

- To use the engine from FPC command-line, you need to setup things yourself. E.g. compile our [[build tool|https://github.com/castle-engine/castle-engine/wiki/Build-Tool]] from the sources you have in `<fpcupdeluxe>/ccr/castle_game_engine/tools/build-tool/`. You can set `$CASTLE_ENGINE_PATH` environment variable to `<fpcupdeluxe>/ccr/castle_game_engine/` .

- The API documentation is not present in the `doc/reference/` , because we don't keep the generated docs inside the repository. That's usually not a problem, as you can [browse the Castle Game Engine API docs online](https://castle-engine.sourceforge.io/apidoc/html/). You can also get [[pasdoc|http://pasdoc.sourceforge.net/]] and generate them yourself by `make html` in `doc/pasdoc`.

# Cross-compilation to Android

*fpcupdeluxe* can setup a cross-compiler for you, to compile to a different OS/CPU than the one you're currently using.

*fpcupdeluxe* is actually a GUI based on fpcup. So, various documentation for fpcup applies also to fpcupdeluxe. In particular, see the http://wiki.lazarus.freepascal.org/fpcup documentation for a list of cross-compilers possible, and how to set them up. Not every combination is trivial, but fpcup/fpcupdeluxe really helps you as much as possible to set it up, and it can download the necessary utilities and libraries in many cases automatically.

To create a cross-compiler for Android, suitable for Castle Game Engine:

- First, follow https://github.com/castle-engine/castle-engine/wiki/Android to install Android SDK, NDK and test them.

- For now, you will need to get fpcupdeluxe from Michalis fork: https://github.com/castle-engine/fpcupdeluxe . Compile it with existing FPC/Lazarus. The need for this will disappear once pull request https://github.com/newpascal/fpcupdeluxe/pull/10 will be integrated in released fpcupdeluxe.

- Get the "cross binutils" and Android libraries:
    1. You can just let fpcupdeluxe download them by itself on the first run.
    2. [Getting them manually is described in details here](http://wiki.lazarus.freepascal.org/fpcup#Android_ARM_crosscompiler) . Copy them from your Android NDK:
        - From `android-ndk-XXX/toolchains/arm-linux-androideabi-4.9/prebuilt/<os-cpu>/bin` copy all the executables to `<fpcupdeluxe>/cross/bin/arm-android`.
        - From `android-ndk-XXX/platforms/android-23/arch-arm/usr/lib/` copy all the files to `<fpcupdeluxe>/cross/lib/arm-android`. We choose `android-23` as this is the Android platform we use by default. See `compile_sdk_version` default value in [[CastleEngineManifest.xml|https://github.com/castle-engine/castle-engine/wiki/CastleEngineManifest.xml-examples]].

- Select CPU=arm, OS=android, and click "Install cross-compiler".

That's it. It's almost too easy (again, much respect to the fpcup and fpcupdeluxe!). Notes:

- The fpcupdeluxe by default uses "hard floats" when compiling Android cross-compiler [[and this is very good (it makes the engine fast)|https://github.com/castle-engine/castle-engine/wiki/Android-FAQ#notes-about-compiling-with-hard-floats--cfvfpv3]].

- It works with FPC trunk as well as stable (tested with FPC 3.0.2, should also work with 3.0.0). You should use FPC >= 3.0.2 (because it gives Android PIC support, which allows using platform >= 23, which is in turn necessary by some [CGE Android components](https://github.com/castle-engine/castle-engine/wiki/Android-Project-Components-Integrated-with-Castle-Game-Engine).

- To compile *stable* Castle Game Engine <= 6.0.2 with the FPC 3.0.2 (only this exact version) for Android, you will need to apply [[this 1-line patch|https://github.com/castle-engine/castle-engine/commit/a83b0bc618f5fa9039c97cde5f47640ce337ba9f]].

# More information about fpcupdeluxe

* http://wiki.lazarus.freepascal.org/fpcupdeluxe
* https://github.com/newpascal/fpcupdeluxe

# Troubleshooting

- The error *"TUniversalInstaller: package DateTimeCtrlsDsgn.lpk not found ... skipping."* can be simply ignored, as far as I know. It seems to occur only the first time you get Lazarus using fpcupdeluxe.

- In case of *"Fatal error: can't create .../fpc300bootstrap/rtl/units/x86_64-linux/cprt0.o"* on Linux/x86_64: see if [Michalis workaround from this thread helps](http://forum.lazarus.freepascal.org/index.php?topic=35223.0).

- When switching between different versions (e.g. FPC stable vs FPC trunk vs NewPascal...), you get an error *"repository URL in local directory and remote repository don't match"*. To solve, just remove the `<fpcupdeluxe>/fpcsrc/` and `<fpcupdeluxe>/lazarus/` directories and rerun. Or choose a different directory, to have various FPC/Lazarus versions installed in parallel.

- If you get something from a GIT repository (e.g. CGE after https://github.com/newpascal/fpcupdeluxe/pull/11 is applied), you will see *"fatal: Not a git repository (or any of the parent directories): .git"* in the output 3x times. Just ignore these errors, and wait for the `git clone` to complete (see the last console line: `Cloning into ...`).

- If you experience crashes (SIGSEGV, acess violation), try to uncheck the *Verbose* option. The component used to display the terminal output is sometimes unstable (esp. with a huge amount of colored text it gets when *Verbose*  is *On*).