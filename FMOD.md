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

```
  <compiler_options>
    <custom_options>
      <option>-dCASTLE_SOUND_BACKEND_ENABLE_FMOD</option>
      <option>-dCASTLE_SOUND_BACKEND_DEFAULT_FMOD</option>
    </custom_options>
  </compiler_options>
```

Note that compiling the FMOD backend means that the application will link to FMOD at startup, so you have to distribute FMOD libraries if you define `CASTLE_SOUND_BACKEND_ENABLE_FMOD` (whether you set `CASTLE_SOUND_BACKEND_DEFAULT_FMOD` or not).

You also have to distribute FMOD library with your application, and (on non-Windows) have it available during compilation. Currently, for Windows you can just do this by copying `fmod.dll` (see below) to your project and adding this to your `CastleEngineManifest.xml` file:

```
  <package>
    <include path="fmod.dll" />
  </package>
```

We will have a more general and cross-platform solution for this in the future.

# Getting FMOD library

To get FMOD libraries create an account on https://www.fmod.com/ , and download "FMOD Studio API". This should include "FMOD Studio API and FMOD Core API" (we actually use only "FMOD Core API" now). Some detailed instructions for popular platforms:

- On _Windows_ "FMOD Studio API" is an install package, and when you run it you get `C:\Program Files (x86)\FMOD SoundSystem\FMOD Studio API Windows` (if installed to the default directory). For Windows 64-bit just copy the DLL from `C:\Program Files (x86)\FMOD SoundSystem\FMOD Studio API Windows\api\core\lib\x64\fmod.dll` alongside the game exe.

    See https://www.fmod.com/resources/documentation-api?version=2.0&page=platforms-windows.html for FMOD + Windows details.

- On _Linux_ "FMOD Studio API" is a tar.gz archive. Unpack it anywhere, and from `api\core\lib\x86_64` subdirectory (assuming you use Linux on x86_64 CPU) copy the 3 `libfmod.so*` files (one is actual library, 2 are just symlinks). It is probably easiest to copy these files to `/usr/local/lib` or anywhere else listed on $LD_LIBRARY_PATH.

    To make it work on user's system, you can create a shell (bash) script that sets `$LD_LIBRARY_PATH` to include your local fmod copy, and then executes the application.

    See https://www.fmod.com/resources/documentation-api?version=2.0&page=platforms-linux.html for FMOD + Linux details.

- On _Nintendo Switch_, the details are in the Nintendo Switch README inside CGE version for Nintendo Switch.

# Limitations

For now, we only support 2D sounds using FMOD. Sound spatialization with FMOD is not implemented yet (although it could be, FMOD is powerful -- requests and pull requests are most welcome).

For now, we use "FMOD Core API", which means that we use FMOD as a general sound loading and playback library, which you can use with regular sound files (wav, OggVorbis and many other formats supported by FMOD). You cannot yet use FMOD Studio to design "sound events" that could be played by CGE.