Table of Contents
=================

* [Introduction](#introduction)
* [Activating FMOD in CGE](#activating-fmod-in-cge)
* [Getting FMOD library and copying it to your project](#getting-fmod-library-and-copying-it-to-your-project)
  * [On Windows](#on-windows)
  * [On Linux](#on-linux)
  * [On Nintendo Switch](#on-nintendo-switch)
* [Limitations](#limitations)

# Introduction

*Castle Game Engine* can use various *backends* for our [sound (CastleSoundEngine unit)](https://castle-engine.io/manual_sound.php). By default we use [OpenAL](https://www.openal.org/) which works nicely, is open-source and cross-platform (works on desktop and mobile). However, you may choose to use another backend.

One of the alternative backends is [FMOD](https://www.fmod.com/), using a commercial (closed-source) FMOD library. FMOD works nicely, and is even more cross-platform (in particular it supports also [Nintendo Switch](https://castle-engine.io/wp/2019/03/23/castle-game-engine-supports-nintendo-switch/)).

Note that using FMOD is not free. See https://www.fmod.com/ for library downloads and pricing.

# Activating FMOD in CGE

Simply define these two symbols at compilation of CGE:

```
CASTLE_SOUND_BACKEND_ENABLE_FMOD
CASTLE_SOUND_BACKEND_DEFAULT_FMOD
```

If you use our [editor](https://castle-engine.io/manual_editor.php) or [[Build Tool]], you can define them in your [[CastleEngineManifest.xml|CastleEngineManifest.xml examples]] file, like this:

```xml
  <compiler_options>
    <custom_options>
      <option>-dCASTLE_SOUND_BACKEND_ENABLE_FMOD</option>
      <option>-dCASTLE_SOUND_BACKEND_DEFAULT_FMOD</option>
    </custom_options>
  </compiler_options>
```

Compiling and using the FMOD backend means that the application will link to FMOD at startup. You have to distribute FMOD libraries if you define `CASTLE_SOUND_BACKEND_ENABLE_FMOD` (whether you set `CASTLE_SOUND_BACKEND_DEFAULT_FMOD` or not). See the next section for details.

# Getting FMOD library and copying it to your project

To get FMOD libraries create an account on https://www.fmod.com/ , and download "FMOD Studio API". This should include "FMOD Studio API and FMOD Core API" (we actually use only "FMOD Core API" now).

Below we give detailed instructions for some popular platforms. See [FMOD platform-specific documentation](https://www.fmod.com/resources/documentation-api?version=2.0&page=platforms.html) for more information.

TODO: We want to simplify the instructions below in the future. The plan is to support `<libraries path="..." />` element in `CastleEngineManifest.xml`, which would allow to specify OS/CPU specific libraries in your project (`aaa.dll` on Windows, `libaaa.so` on Linux etc., in subdirectories named like `${CPU}-${OS}`) and let the CGE build tool automatically do everything that is necessary. For now, follow the steps below for Windows and Linux.

## On Windows

_"FMOD Studio API"_ on Windows is an install package, and when you run it you get `C:\Program Files (x86)\FMOD SoundSystem\FMOD Studio API Windows` (if installed to the default directory). For Windows 64-bit just copy the DLL from `C:\Program Files (x86)\FMOD SoundSystem\FMOD Studio API Windows\api\core\lib\x64\fmod.dll` alongside the game exe.

You also have to distribute FMOD library with your application. Currently, it is easiest to add this to your `CastleEngineManifest.xml` file:

```xml
  <package>
    <include path="fmod.dll" />
  </package>
```

## On Linux

_"FMOD Studio API"_ on Linux is a tar.gz archive. Unpack it anywhere, and from `api\core\lib\x86_64` subdirectory (assuming you use Linux on x86_64 CPU) copy the 3 `libfmod.so*` files (one is actual library, 2 are just symlinks). We advise copying these 3 files to the `libraries/x86_64-linux/` subdirectory of your project.

The dynamic library must be known even during compilation (as Unix linker checks the symbols when linking). To make it work, compile on Linux with command-line option `-k-Llibraries/x86_64-linux/` for FPC (this passes the `-Llibraries/x86_64-linux/` option to the linker, which means "look for libraries in `libraries/x86_64-linux/`). You can do this by adding to `CastleEngineManifest.xml` this:

```xml
 <compiler_options>
    <custom_options>
      <option>@fpc-options.cfg</option>
      <!-- 
        And keep here existing custom options, 
        e.g. 2 lines with -dCASTLE_SOUND_BACKEND_xxx that you
        probably added following the section above.
        Alternatively, you could move all options to fpc-options.cfg .
      -->
    </custom_options>
  </compiler_options>
```

Then create `fpc-options.cfg` file with these contents:

```
#ifdef LINUX
#ifdef CPUX86_64
-k-Llibraries/x86_64-linux/
#endif
#endif
```

To make it work on user's system, create a shell (bash) script that sets `$LD_LIBRARY_PATH` to include your local fmod copy, and then executes the application. Like this:

```bash
#!/bin/bash
set -e
# Include current directory in LD_LIBRARY_PATH, to find fmod dynamic library
export LD_LIBRARY_PATH="${LD_LIBRARY_PATH}:libraries/x86_64-linux/"
./play_sounds # <- replace this with name of your application
```

Save this file e.g. under `run.sh` name, do `chmod +x run.sh`, and now you can execute it like `./run.sh`.

You also have to distribute FMOD library, and `run.sh` with your application. Add this to your `CastleEngineManifest.xml` file:

```xml
  <package>
    <include path="run.sh" />
    <include path="libraries/x86_64-linux/" recursive="True" />
  </package>
```

(If your `CastleEngineManifest.xml` already contained `<package>`, then merge their contents instead of adding new `<package>` element.)

## On Nintendo Switch

The details are in the Nintendo Switch README inside CGE version for Nintendo Switch.

# Limitations

For now, we only support 2D sounds using FMOD. Sound spatialization with FMOD is not implemented yet (although it could be, FMOD is powerful -- requests and pull requests are most welcome).

For now, we use "FMOD Core API", which means that we use FMOD as a general sound loading and playback library, which you can use with regular sound files (wav, OggVorbis and many other formats supported by FMOD). You cannot yet use FMOD Studio to design "sound events" that could be played by CGE.