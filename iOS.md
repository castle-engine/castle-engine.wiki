* [Supported iOS Devices](#supported-ios-devices)
* [Overview and Examples](#overview-and-examples)
* [Building the App](#building-the-app)
  * [Get Mac OS X and XCode](#get-mac-os-x-and-xcode)
  * [Install FPC for Mac OS X](#install-fpc-for-mac-os-x)
  * [Installing FPC cross-compilers for iPhone and iPhoneSimulator](#installing-fpc-cross-compilers-for-iphone-and-iphonesimulator)
  * [iPhone Simulator is not an iPhone emulator](#iphone-simulator-is-not-an-iphone-emulator)
  * [Using the build tool](#using-the-build-tool)
  * [Alternative: Using the library in src/library/](#alternative-using-the-library-in-srclibrary)
* [Debugging the Pascal Code without iOS](#debugging-the-pascal-code-without-ios)
* [Some limitations of the library approach](#some-limitations-of-the-library-approach)
* [More information about FPC and iOS](#more-information-about-fpc-and-ios)
* [Alternative: Using FPC trunk (unstable)](#alternative-using-fpc-trunk-unstable)

Supported iOS Devices
=====================

The engine should work with all devices running iOS 4.2 or newer. It was successfully tested with iOS 5.1, iOS 7, and the most recent iOS 10. The engine runs flawlessly on iPhone Simulator as well.

Overview and Examples
=====================

There are two ways to use the engine on iOS:

1. Use the [[build tool]] to compile and package your game for iOS. Doing it is a matter of preparing [[CastleEngineManifest.xml|CastleEngineManifest.xml examples]] for your project (with `game_units` or `ios_source` defined), and then running <code>castle-engine package --target=ios</code>. This gives you a ready project that you can open, run and publish from XCode. **This is the advised approach if you develop games using Object Pascal**.

    Various engine examples demonstrate this approach. Try e.g. `examples/2d_dragon_spine_game/` or `examples/2d_standard_ui/zombie_fighter/` .

2. Another way is to use the library from `src/library`. This can be compiled to a static library (.a) and this file can be added to your custom Xcode project. **This approach is useful if you want to use the engine as a VRML/X3D file viewer, and wrap it in a custom code and user-interface in XCode**.

    An example application using this approach is located in `examples/library/ios_tester`.

Building the App
================

## Get Mac OS X and XCode

You will need any Mac computer with XCode installed (available in Mac App Store, free).
<!-- While parts of the process can be done on any platform, but ultimately building and running requires Apple proprietary tools (XCode and friends), which are available only on Mac OS X. -->

Note: If you browse the documentation on http://wiki.freepascal.org/iPhone/iPod_development , it will talk about XCode templates and proprietary iOS SDK headers. For the sake of developing games using Castle Game Engine, this can be ignored -- we don't need these headers or templates (since our entire GUI is drawn using GLES through Castle Game Engine).

## Install FPC for Mac OS X

You will need to install this before installing the cross-compiler.

- Go to https://sourceforge.net/projects/freepascal/files/Mac%20OS%20X/
- Select latest stable version (like `3.0.2` at the time of writing this)
- Download the regular compiler (for Mac OS X) from there (like `fpc-3.0.2.intel-macosx.dmg` at the time of writing this).

The FPC compiler needs the "XCode command-line developer tools" installed. In short, open */Applications/Utilities/Terminal* and execute `xcode-select --install`.

See https://castle-engine.sourceforge.io/macosx_requirements.php for more information about developing desktop applications for Mac OS X using Castle Game Engine.

## Installing FPC cross-compilers for iPhone and iPhoneSimulator

You will need to have FPC cross-compilers able to create these OS/CPU combinations:

- `iphonesim/i386` and `iphonesim/x86_64` applications (for the iPhone simulator)
- `darwin/arm` and `darwin/aarch64` applications (for the actual iPhone device). Note: `aarch64` is also called `arm64`.

It's easiest to get them from the FPC:

- Go to https://sourceforge.net/projects/freepascal/files/Mac%20OS%20X/
- Select latest stable version (like `3.0.2` at the time of writing this)
- Download the cross-compiler for iOS from there, `xxx-macosx.cross.ios.dmg` from there (like `fpc-3.0.3.intel-macosx.cross.ios.dmg` at the time of writing this). Install this.

Before attempting the compilation of a full program, we advise testing that your `fpc` is installed OK and supports the necessary platforms.

*First, test that you can compile for the necessary CPUs*. The cross-compiler for each CPU is actually a different FPC executable, so the lines below will make an error immediately if you cannot cross-compile to the given CPU. The desired result is that they should answer _No source file name in command line_.

~~~~
fpc -Pi386    -l # maybe add -V3.0.3
fpc -Px86_64  -l # maybe add -V3.0.3
fpc -Parm     -l 
fpc -Paarch64 -l 
~~~~

Note: Add `-V3.0.3` to the lines marked above, if you use the official "FPC for iOS" installed from `fpc-3.0.3.intel-macosx.cross.ios.dmg` file. See the `Getting Started - iOS.rtf` file inside for explanation.

<!-- You can add `-it` to see the list of supported OSes for each one. -->

*Second, test the actual compilation.*

~~~~
cd /tmp/
echo 'library test_compilation; begin end.' > test_compilation.lpr

SIMULATOR_SDK='/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneSimulator.platform/Developer/SDKs/iPhoneSimulator.sdk'
fpc -Pi386    -Tiphonesim -WP5.1 -XR${SIMULATOR_SDK} test_compilation.lpr # maybe add -V3.0.3
fpc -Px86_64  -Tiphonesim -WP5.1 -XR${SIMULATOR_SDK} test_compilation.lpr # maybe add -V3.0.3

DEVICE_SDK='/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS.sdk'
fpc -Parm     -Tdarwin    -WP5.1 -Cfvfpv3 -Cparmv7 -XR${DEVICE_SDK} test_compilation.lpr
fpc -Paarch64 -Tdarwin    -WP5.1                   -XR${DEVICE_SDK} test_compilation.lpr
~~~~

Every `fpc` invocation should create `libtest_compilation.dylib`.

The reasons behind some of these compiler options:
- We test by compiling a library, not a program. Compiling a program fails at linking:
    - iphonesim/i386 error: Undefined symbols for architecture i386: "___keymgr_dwarf2_register_sections", referenced from:
    - iphonesim/x86_64 error: Undefined symbols for architecture x86_64: "___keymgr_dwarf2_register_sections"
    - darwin/arm error: Undefined symbols for architecture armv7: "start"
- We use -WP5.1, otherwise the `darwin/arm` fails at linking (error: *symbol dyld_stub_binding_helper not found, normally in crt1.o/dylib1.o/bundle1.o for architecture armv7*).
- The additional parameters (the -XRxxx, and -Cfvfpv3 -Cparmv7) come from the `Getting Started - iOS.rtf` file from the FPC for iOS package.

## iPhone Simulator is not an iPhone emulator

The <i>iPhone Simulator</i> is *not* an emulator of a real iPhone device, i.e. it does not emulate the processor (like ARM) inside the iPhone. Rather, it's a modified version of the normal (desktop) Mac OS X system, running on a normal (i386 or x86_64) CPU.

See "iPhone Simulator is not iPhone" on http://wiki.freepascal.org/iPhone/iPod_development for more information.

This should help you understand why we did some things above, e.g. why do we have a special compilation target for <i>iPhone Simulator</i> (because we cannot just run in the simular the application compiled for an actual iPhone), and why it works fast (because it doesn't emulate the iPhone CPU).

This is in contrast to the Android emulator.

## Using the build tool

1. Make sure the [[build tool|build tool]] is available on $PATH, so you can call `castle-engine` in the terminal.
2. Run in terminal:
    ~~~~
    cd <castle-engine>/examples/2d_dragon_spine_game/
    castle-engine package --target=ios
    ~~~~
    **Tip: You can speedup this process**: The `package` command by default cleans and recompiles everything, to make sure everything is recompiled for the current mode (which is a _release mode_ by default). When developing, it's often useful to make this process quicker, and recompile only what changed. Do this by adding `--fast` option:
    ~~~~
    cd <castle-engine>/examples/2d_dragon_spine_game/
    castle-engine package --target=ios --fast
    ~~~~
3. Run *XCode* and open the resulting project in `<castle-engine>/examples/2d_dragon_spine_game/castle-engine-output/ios/xcode_project/`. 
4. Run the project from XCode (*Command + R*), to see your game working in an *iPhone simulator*.

    **Tip: Scale the simulator window:** You will often want to change scaling using the simulator *Window -> Scale -> xxx* menu item. Otherwise, the simulator window may be huge compared to your desktop.

    **Tip: Running on a real, physical device:** It works out of the box! You only need to set the *Development Team* in XCode, or set `<ios team="xxx" />` attribute in [[CastleEngineManifest.xml|CastleEngineManifest.xml examples]].

    <a href="https://castle-engine.sourceforge.io/images/original_size/xcode_select_team.png"><img src="https://castle-engine.sourceforge.io/images/thumb_size/xcode_select_team.png" alt="Selecting a team in XCode"></a>

## Alternative: Using the library in src/library/

Compile the engine library `cge_library.a` by:

~~~~
cd <castle-engine>/src/library/
./compile-iOS.sh
~~~~

The script automatically compiles a static library that works with both a real device and the iPhoneSimulator.

And now you can open an example XCode project in `castle_game_engine/examples/library/ios_tester/`, run it (*Command + R*), and see that it works in the simulator!

_Note: you can uncomment debug or release compile flags inside `compile-iOS.sh`._

**To create your own applications**:

Unlike Android version of your app, the engine relies on OpenGL ES context prepared by iOS SDK in Xcode. So for this, just create a new Xcode iOS project. The easiest way to work with OpenGL ES on iOS is to use GLKViewController and GLKView.

Once correctly prepared (either from Storyboard or entirely from code), add compiled library (cge_library.a) and the header file (castleengine.h) to the project. In source code, just initialize the engine calling the appropriate functions, and connect _update_ function of GLKViewController with CGE_Update() and _glkView:drawInRect:_ to CGE_Render().

Please refer to ios_tester project in castle_game_engine/examples/library.

All resources needed by your app have to be added to the Xcode project as in any other iOS app. Xcode will automatically copy them to the compiled bundle.

**User Interaction**

To enable user interaction to the engine, there is only one possibility at the moment: simulate mouse events. Add tap, pan and/or pinch gesture recognizers to the GLKView, and pass the events to the engine. Please refer to the example ios_tester project again. As a downside of this approach, there is no multi-touch support possible. We plan to support and process multi-touch gestures automatically in the engine in the future.

**Recapitulation**

To describe the process when using the library interface:

1. Compile the library using castle_game_engine/src/library/compile-iOS.sh
1.  Add cge_library.a and castleengine.h to your Xcode project
1.  Prepare GLKViewController and init the OpenGL ES context
1.  Init the engine (CGE_Open, CGE_SetUserInterface, CGE_Resize, CGE_Close)
1.  Connect GLKViewController update and draw to CGE_Update and CGE_Render
1.  Process touch gestures

# Debugging the Pascal Code without iOS

Same instructions as for [[Testing mobile (OpenGL ES) rendering without an Android|https://github.com/castle-engine/castle-engine/wiki/Android-FAQ#testing-mobile-opengl-es-rendering-without-an-android]] apply here too, as the Pascal code is platform independent.

# Some limitations of the library approach

The Pascal library can only *react* to some events of the main program, and cannot *cause* some actions.

The event loop is controlled only by the main program. This means that Application.ProcessMessages does not work. The library cannot force the main process to handle some events, and wait for something to happen. This means that you cannot use Application.ProcessMessages, or things depending on them: 

* CastleMessages (functions in this unit make modal windows, running a message loop inside and only returning when user exits --- similar to ShowMessage in LCL),
* CastleWindowProgress (it wants to process messages and redraw the screen inside Progress.Step).

However, you can still use the UI of messages and progress bar, by using TCastleDialog and TCastleProgressBar controls. You just have to continuously watch/update them yourself, for example in your Window.OnUpdate event.

You also cannot use the Window.Open and Window.Close from the Pascal code to force recreating OpenGL context. The context creation/destruction is only caused by the main program.

# More information about FPC and iOS

* http://wiki.freepascal.org/iPhone/iPod_development
* http://wiki.lazarus.freepascal.org/Portal:iOS
* Building FPC and cross-compiling: http://www.stack.nl/~marcov/buildfaq/
<!-- Old: http://www.ragnemalm.se/lightweight/iphone-install/iphone-installation.html -->

# Alternative: Using FPC trunk (unstable)

Instead of using the stable FPC (3.0.2 / 3.0.3 now), you can try using the latest FPC trunk version (3.1.1 now). You need to install 4 cross-compilers, for all 4 platforms that are included in the _"iOS target"_:

1. arm / darwin
2. aarch64 / darwin
3. iPhoneSimulator / i386
4. iPhoneSimulator / x86_64

An easy way to install cross-compilers is to use [[fpcupdeluxe|fpcupdeluxe]]. Notes:

* iPhoneSimulator is called _i-sim_ in the fpcupdeluxe UI.
* Our build tool uses the `fpc` binary available on your `$PATH` environment variable. Make sure you create an appropriate symlink to make it call the FPC installed by [[fpcupdeluxe (this wiki page describes this)|fpcupdeluxe]].

When you compiled your own FPC version, you will want to use `--fpc-version-iphone-simulator ""` on the command-line to the build tool. Otherwise the build tool will try to call FPC 3.0.3 for iPhone Simulator target (because the standard FPC 3.0.2 / 3.0.3 mix requires this). So you will usually call this in your project:

```
$ fpc -v
Free Pascal Compiler version 3.0.2 [2017/02/12] for i386
...
$ castle-engine package --target=ios --fpc-version-iphone-simulator "" --fast
...
Compiling project "drawing_toy" for target "ios" in mode "release".
FPC version: 3.1.1
FPC executing...
Compiling Release Version
...
Target OS: Darwin/iPhoneSim for i386
...
Target OS: Darwin/iPhoneSim for x86_64
...
Target OS: Darwin for ARM
...
Target OS: Darwin for AArch64
```

TODO: Uh, right now FPC 3.1.1 seems to crash when compiling our engine for Darwin/AArch64 (other combinations work OK). That's an FPC 3.1.1 bug (not reported yet, as we have not yet identified the exact cause or distilled a testcase to submit -- if you want to help, it would be much appreciated).
