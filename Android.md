You can create games (and other applications) for Android using our Castle Game Engine.

* [Supported Android devices](#supported-android-devices)
* [Overview and examples](#overview-and-examples)
  * [Compiling](#compiling)
* [Installing Android tools](#installing-android-tools)
  * [Install Android SDK requirements](#install-android-sdk-requirements)
  * [Install Android SDK](#install-android-sdk)
  * [Adjust environment after installing SDK](#adjust-environment-after-installing-sdk)
  * [Install Android NDK](#install-android-ndk)
  * [Adjust environment after installing NDK](#adjust-environment-after-installing-ndk)
  * [Test NDK](#test-ndk)
  * [FPC for Android](#fpc-for-android)
  * [Test compiling and running android_demo](#test-compiling-and-running-android_demo)
* [Developing your Android applications](#developing-your-android-applications)
  * [Loading and packaging game data](#loading-and-packaging-game-data)
  * [Saving user preferences and savegames](#saving-user-preferences-and-savegames)
  * [Signing a release apk](#signing-a-release-apk)
  * [Logging](#logging)
  * [Is it possible to test our games using Android emulator from SDK?](#is-it-possible-to-test-our-games-using-android-emulator-from-sdk)
  * [Is it possible to test OpenGL ES rendering without Android?](#is-it-possible-to-test-opengl-es-rendering-without-android)
  * [Debugging running application (on an Android device) using ndk-gdb](#debugging-running-application-on-an-android-device-using-ndk-gdb)
  * [WideString manager](#widestring-manager)
* [Internal information](#internal-information)
  * [Alternative way to setup ndk-gdb manually](#alternative-way-to-setup-ndk-gdb-manually)
  * [AndroidManifest.xml](#androidmanifestxml)
  * [Notes about compiling with hard floats (-CfVFPV3)](#notes-about-compiling-with-hard-floats--cfvfpv3)

# Supported Android devices

Any Android >= 2.3 with OpenGL ES 2.0 is OK. This practically includes all existing Android devices. We have successfully tested our games on various Android versions, from 2.3.0 up to the latest Android 6.0. You can check whether your device supports OpenGLES 2.0 e.g. using this app: https://play.google.com/store/apps/details?id=nl.svdree.glesinfo .

# Overview and examples

The engine sources include many examples, and many of them are cross-platform and can be tested on Android. In particular, check out:

* examples/android/android_demo/ - shows 3D world and navigation and graphic effects on Android,
* examples/2d_dragon_spine_android_game/ - shows 2D animation and Google Play Games integration on Android,
* http://castle-engine.sourceforge.net/darkest_before_dawn.php - a complete 3D game, with full source code, for Android and standalone, using our engine.

## Compiling

Almost all of the Pascal code is actually platform-neutral.

Main game unit, inside android_demo/game.pas, does not deal with any Android specifics at all. **You can compile the same game code for Android or standalone (Linux, Windows, MacOSX...)**. The differences between Android and standalone are only inside the tiny .lpr files inside android_demo/ :

* For Android, you use androiddemo.lpr. It uses our Game unit, and adds tiny Android-specific initialization code. This is compiled with FPC to a library (libandroiddemo.so), which is then processed with Android SDK tools to a normal Android application (.apk). We explain this process in more detail in the next sections.

* For standalone (Linux, Windows, MacOSX...), you use androiddemo_standalone.lpr.  Again it uses our Game unit (the same one as for Android!), and starts a "normal" program. Underneath, it uses GTK/WinAPI/Xlib or other backend of the CastleWindow unit. You compile this as a normal FPC program (using the Lazarus, or the shell script), to binary/executable for your OS.

The compilation process may be done manually, by calling FPC and then using Google Android SDK and NDK tools directly. However, we strongly advise using our [Build Tool](Build Tool) to compile and package Android programs. The build tool makes the task much easier, hiding as much as possible Android specifics from you. With the build tool, you only need to create a tiny xxx_android.lpr file in your project (basically, you can copy it from any Android example in our engine), and the [Build Tool](Build Tool) takes care to compile it correctly, and then to create an apk (Android package) from it.

# Installing Android tools

To be able to develop Android application, you need some tools from Google, and you need FPC that can compile code to an Android.

## Install Android SDK requirements

Install Java stuff required by Android SDK to work:

* Install Java JDK (Java Development Kit). E.g. on Debian you can install openjdk-7-jdk.
* Install "ant" (a build tool commonly used in Java world). 
    * On Debian, just install "ant" package. 
    * On Windows, install from the official page http://ant.apache.org/bindownload.cgi , unpack the downloaded binary archive to anywhere you like, and make sure to add ...\apache-ant-XXX\bin to your $PATH environment variable.

## Install Android SDK

Install Android SDK from http://developer.android.com/sdk/index.html .

You can choose the version with or without Android Studio, it doesn't matter for our needs. When developing games using our engine, you will only use Object Pascal (it is not necessary to write a single line of Java). However, if you want to *really* understand Android development, I recommend you first create and deploy a simple Java application using the SDK. At least compile a "Blank Activity" using Android Studio in SDK, or (even better) follow http://developer.android.com/training/basics/firstapp/index.html . This will help you understand and test how Android SDK works, which may be useful later if you encounter trouble.

* Once you have the Android SDK, you still need to install particular SDK components. Install at least the "android-19" target (that is correct, we choose a rather new target, because we generally choose the latest target available for NDK + SDK for which we're ready; the *minimal* Android version is still low, it is API 2.2 (version 8)).

## Adjust environment after installing SDK

* On $PATH: put .../sdk/tools/ and .../sdk/platform-tools/
* You can (but may not have to, depends on your system and configuration) also set $JAVA_HOME environment variable, to point to your newly installed JDK.
* You can (but may not have to) set $ANDROID_HOME environment variable, to point to your .../sdk/ dir.

## Install Android NDK

Install Android NDK from http://developer.android.com/tools/sdk/ndk/index.html .

## Adjust environment after installing NDK

* On $PATH: put the NDK subdirectory containing arm-linux-androideabi-as for your platform, for example .../android-ndk-XXX/toolchains/arm-linux-androideabi-4.6/prebuilt/linux-x86/bin . Where "arm-linux-androideabi-4.6" is the Android platform version, just choose latest "arm-linux-androideabi-XXX". And the "prebuilt/linux-x86" should correspond to your normal, desktop OS (you probably have only one subdirectory inside "prebuilt/" anyway), use "linux-x86" if you work on Linux 32-bit. 
* Also on $PATH: add to the $PATH the main NDK directory, with "ndk-build" tool (this is expected by our [Build tool]).

## Test NDK

It is a good idea at this point to test compiling (and deploying to your actual Android device) some example code from the NDK --- before you start playing with Android from ObjectPascal. This allows to make that you configured everything correctly.

For example compile and install (on Android device, typically connected through USB) the "hello-gl2" demo from NDK. You can do it like this from the command-line:

~~~~
cd ndk/samples/hello-gl2/
android update project -p . --target android-19
ndk-build # should create library and friends in libs/armeabi/libhello-jni.so
ant debug
adb install bin/GL2JNIActivity-debug.apk # use -r to reinstall even if already installed

# And then run GL2JNI on your device.
# I recommend trying also the sample ndk/samples/native-activity .
# This tests NativeActivity, that we use in our engine to integrate with Android.
~~~~

## FPC for Android

You need a special version of FPC (Free Pascal Compiler, http://freepascal.org/): a cross-compiler to Android. This means that FPC can run on your normal OS/processor (Linux, Windows, MacOSX...) and can produce binaries for Android. "Android" more precisely means "*Android OS (based on Linux) + Android processor (usually ARM)*".

We require using FPC 3.0.0 or later (you can use the bleeding-edge FPC version from SVN). *Do not use FPC 2.6.x* --- it has some problems on Android.

* Make sure you have installed the latest stable FPC version (3.0.0 at the time of this writing), it is required to compile (bootstrap) new FPC version.
* Get and compile FPC from SVN.

Here'a an example how to do it from the command-line.

~~~~
svn checkout http://svn.freepascal.org/svn/fpc/trunk/

# Of course adjust INSTALL_PREFIX below.
# -CfVFPV3 is necessary for hard floats, this way the engine works much faster.
make clean crossall crossinstall OS_TARGET=android CPU_TARGET=arm CROSSOPT="-CfVFPV3" INSTALL_PREFIX=$HOME/installed/fpc/android

# It is also advised to compile and install a "normal" FPC binaries and units,
# not cross-compiling,
# for compiling to your normal OS with the same FPC version.
make clean all install INSTALL_PREFIX=$HOME/installed/fpc/android

# On Unix (not on Windows), this is also useful for comfort:
cd $HOME/installed/fpc/android/bin
ln -s ../lib/fpc/3.1.1/ppcrossarm .
ln -s ../lib/fpc/3.1.1/ppc386 .
~~~~

* See http://wiki.freepascal.org/Android for links to more info.

Add paths to NDK dirs to your ~/.fpc.cfg (see http://www.freepascal.org/docs-html/user/usersu10.html if you're unsure where's your configuration file; you can create a new one using "fpcmkcfg" program). This way FPC will find the correct NDK tools to link your programs:

~~~~
#ifdef android
#ifdef cpuarm
-Fl/home/michalis/sources/android/ndk/platforms/android-19/arch-arm/usr/lib/
#endif
#ifdef cpu386
-Fl/home/michalis/sources/android/ndk/platforms/android-19/arch-x86/usr/lib/
#endif
#endif
~~~~

Also, double check that your FPC config does not contain any weird -XP option. FPC can correctly determine it at runtime, and having it set in config file does more harm than good --- unless you know what it does and why you use it.

## Test compiling and running android_demo

You should have everything set up now. Let's try compiling and running our android_demo application, in castle_game_engine/examples/android/android_demo/ .

1. First compile and run a normal standalone version, in androiddemo_standalone.lpr . Just compile and run it as usual, using Lazarus or "androiddemo_standalone_compile.sh" script (which simply executes FPC from command-line with proper options).

2. Then compile a standalone version using our [Build tool], by calling

  ~~~~
castle-engine compile
~~~~

3. Now compile the Android application using our [Build tool], by caling

  ~~~~
castle-engine compile --os=android --cpu=arm
~~~~

  This should create "libandroiddemo.so" file, using FPC for Android and Android NDK tools.

4. If all is well, go one step further, create an Android package using

  ~~~~
castle-engine package --os=android --cpu=arm
~~~~

  This recompiles a release version and creates a ready xxx.apk file that you can install on your Android device.

5. You can install and run the apk if your Android phone is connected to your computer (through USB cable).

  ~~~~
adb devices # should show your device in response
castle-engine install --os=android --cpu=arm
castle-engine run --os=android --cpu=arm
~~~~

  These commands install and run the application using Android SDK tools underneath. They show the log of your running application, which is very useful for testing.

  At this point, you have a ready apk file, which you can upload / install / run just like any other application, using any Android tool. You can also upload it to Google Play and release your game! Go for it!:)

# Developing your Android applications

## Loading and packaging game data

**Simple answer:**

1. When developing a game, put all your game  data under the "data/" subdirectory. 
2. Then load it wrapping in ApplicationData, for example use LoadImage(ApplicationData('gui/blabla.png')) to load an image stored under data/gui/blabla.png .

The above approach makes your code 100% working on both Android and standalone platforms. Our [Build tool] will automatically package the "data/" subdirectory correctly.

**Longer explanation about what happens under the hood:**

From an Android application, you *can* read files on a normal filesystem, just like on any other Unix. Like 'file:///sdcard/my_texture.png'. However, it's not a proper way to distribute your game data. You should put your data inside Android project assets/ folder, and then the Android build tools will automatically pack them inside the application package (xxx.apk file), and then you can open them at runtime using URLs like 'assets:/my_texture.png'. This works for all our engine loading routines, so you can load textures, 3D data, just anything (you can use the Download function, see http://castle-engine.sourceforge.net/tutorial_network.php , to load your own data this way too). Usage of "assets:/" prefix to mark Android assets in URLs is consistent at least with Qt, see http://qt-project.org/doc/qt-5.1/qtdoc/platform-notes-android.html#assets-file-system .

Our ApplicationData function on Android by default returns paths under assets:/, so we assume that you will put your game data there. Our build tool by default puts your entine "data/" subdirectory within Android "assets/". So it all matches, and by default stuff "just works":)

## Saving user preferences and savegames

Simply use the global UserConfig (in CastleConfig unit) to load/save your settings. See http://castle-engine.sourceforge.net/tutorial_user_prefs.php . This is the same mechanism as with standalone code.

Just like with standalone code, you explicitly call "UserConfig.Load" and "UserConfig.Save" whenever you need. You will usually call "UserConfig.Load" in your Application.OnInitialize handler, to load user preferences at the beginning of your application. You will usually call "UserConfig.Save" when user confirms the preferences change --- the exact moment depends on the game UI flow. Don't wait too long before saving the user preferences --- on Android, you application may be killed at any moment.

**Miscellaneous knowledge:** You can find and use a special define in castlewindow_android.inc to handle (in native code) automatic saving/loading of UserConfig when Android kills our activity and then runs it again. This is *not* a mechanism for persistent user data.

## Signing a release apk

To create a "release" apk (one that you can distribute, e.g. through WWW or by uploading it to Google Play) you need to create your private key, and use it to sign your packages. See Android signing documentation http://developer.android.com/tools/publishing/app-signing.html for description how to create and manage your key store.

Once you have your keys, you need to tell our [Build tool] to use them. You do this by creating <tt>AndroidAntProperties.txt</tt> file at the top of your project (along the <tt>CastleEngineManifest.xml</tt> file). Add there these lines:

~~~~
key.store=<path-to-your-keystore>
key.alias=<key-alias-in-your-keystore>
key.store.password=<my-password>
key.alias.password=<my-password>
~~~~

This will allow you to create release apk files (our [Build tool] will automatically use it when making a "package" in "release" mode). If you don't use our [Build tool], place analogous options inside <tt>ant.properties</tt> file in your Android project directory (along the <tt>AndroidManifest.xml</tt>).

## Logging

Use our CastleLog unit (see http://castle-engine.sourceforge.net/tutorial_log.php). It uses standard Android features for logging.

Our logs are visible as part of "logcat", visible using many tools, e.g. command-line "adb logcat". It's usually comfortable to filter by your program name, e.g. "adb logcat | grep androiddemo" (although, in case of mysterious crashes at startup, take a look at the full log, not filtered; some important startup info may not be marked with application name). You set the program name using OnGetApplicationName in Pascal.

## Is it possible to test our games using Android emulator from SDK?

Yes!

With new versions of Android emulator it is possible to run OpenGL ES applications (see http://android-developers.blogspot.com/2012/04/faster-emulator-with-better-hardware.html , emulator can now handle apps using OpenGL ES 2.0 and hard floats). Although the applications run very slow in the emulator, but that's a general problem with Android emulator.

Note: you will need to check "*Use Host GPU*" in emulator options. Otherwise the app will stop and in the log (Android logcat) you will see a message "*Emulator without GPU emulation detected*.".  Also, make sure your device is created with sufficient space (on *Internal storage* or *SD Card*).

## Is it possible to test OpenGL ES rendering without Android?

Absolutely.

You can compile a standalone program, for your normal OS, using OpenGLES instead of traditional desktop OpenGL. It's a great way to test your application (and our OpenGLES renderer :) before actually compiling it for Android.

Just define OpenGLES symbol (in castle_game_engine/src/castleconf.inc, or put -dOpenGLES on the command-line, or add it to your fpc.cfg file). Then recompile (the engine and your game) with FPC.

Be sure to also install an OpenGL ES library (with EGL). Unlike normal OpenGL, it is **not** something automatically installed on your OS. On Linux, you can install OpenGL ES + EGL by installing packages libgles2-mesa-dev and libegl1-mesa-dev (these are Debian names, other distros probably have something similar). On Windows, you can install [Mali OpenGL ES 2.0 Emulator by ARM](http://malideveloper.arm.com/develop-for-mali/tools/opengl-es-2-0-emulator/). Also this post has useful links: http://www.g-truc.net/post-0457.html , in particular http://code.google.com/p/angleproject/ looks nice.

## Debugging running application (on an Android device) using ndk-gdb

If you use our [Build tool] for compilation, the debug apk is already prepared such that you can debug it with "ndk-gdb". You still must run ndk-gdb within temporary Android project, like this:

1. Create a debug Android package with --verbose and --leave-temp options:

  ~~~~
castle-engine package --os=android --cpu=arm --mode=debug --verbose --leave-temp
~~~~

  Install the apk and run it using any way you like, for example by

  ~~~~
castle-engine install --os=android --cpu=arm
castle-engine run --os=android --cpu=arm
~~~~

2. In the output of "castle-engine package ..." command, look for line like

  ~~~~
Created temporary dir for package: /tmp/castle-engine902711
~~~~

3. Run ndk-gdb by

  ~~~~
cd /tmp/castle-engine902711
ndk-gdb
~~~~

  Then debug, using ndk-gdb console just like a usual GDB.

  You can set breakpoints (and the tab key will auto-complete symbols, including Pascal symbols (uppercased)). Below is a sample ndk-gdb session. As you can see, breakpoints on Pascal symbols work (like internal fpc_raiseexception, or function WindowResize defined in game.pas). Line numbers, printing values of variables, and everything else works fine as well :)

  ~~~~
(gdb) continue 
Continuing.
break ^C
Program received signal SIGINT, Interrupt.
0x400f5ae0 in epoll_wait ()
   from ....examples/android/android_demo/android/obj/local/armeabi/libc.so
(gdb) break fpc_raiseexception 
Breakpoint 1 at 0x521945c0
(gdb) break WINDOWRESIZE 
Breakpoint 2 at 0x521a8420: file examples/android/android_demo/game.pas, line 228.
(gdb) continue 
Continuing.
[New Thread 12903]
[Switching to Thread 12903]

Breakpoint 2, WINDOWRESIZE (CONTAINER=0x517e2894)
    at examples/android/android_demo/game.pas:228
228	  Image.AlignHorizontal(prLow, prLow, Margin);
(gdb) print MARGIN 
$1 = 10
~~~~

It is probably possible to use Lazarus to even have a graphical debugger. TODO: if you have working instructions how to use ndk-gdb with Lazarus, please fill this.

## WideString manager

Don't worry about it - WideString manager is automatically handled for you. This means that international strings just work.

Note that WideString manager may not be installed when units "initialization" section is run. (This is a limitation of some Android versions.) But it will for sure be installed when Application.OnInitialize is called.

**Background**: Having a WideString manager is important if you use WideStrings (e.g. with standard FPC units to handle XML, like DOM) with non-ASCII characters (e.g. regional characters specific to some language). Our engine uses UTF-8 for displaying strings with TCastleFont, and VRML/X3D use UTF-8 encoding by default. So we need to be able to convert between WideStrings and AnsiStrings with UTF-8. This is what the "WideString manager" is for.

Our engine includes and correctly initializes manager from CastleAndroidCWString, which is a slightly modified version of FPC CWString for Android (to initialize with delay, required by some Android versions).

# Internal information

The information below may be helpful is you do something very non-standard with our engine code and Android. For usual development, it should not be necessary to know this stuff.

Alternative way to setup ndk-gdb manually
----

If you don't use our [Build tool] for compilation, instead creating Android project manually, then you need to follow more manual way to create a debuggable apk. 

1. Compile your library with debug settings, to have debug information. If you use our castle-fpc.cfg to compile, this is as simple as changing -dRELEASE to -dDEBUG in your compilation script.
2. In your android project directory, create jni/Android.mk file (creating also jni/ subdirectory). The NDK expects to find that file, to know the architecture for which you're compiling, and to create gdb stuff that will be necessary later.

  Inside Android.mk file place this:

  ~~~~
LOCAL_PATH := $(call my-dir)

include $(CLEAR_VARS)
LOCAL_MODULE := libandroiddemo
LOCAL_SRC_FILES := libandroiddemo.so
include $(PREBUILT_SHARED_LIBRARY)
~~~~

3. Compile your library libandroiddemo.so, and place it inside jni/ subdirectory, right next to the Android.mk file created above.
4. Call "ndk-build". Actually, it is best to do "export NDK_DEBUG=1 && ndk-build" on (Unix) command-line, then you can omit next step (no need for android:debuggable="true"). This will create files libs/armeabi/libandroiddemo.so and libs/armeabi/gdbserver and libs/armeabi/gdb.setup.
5\. In your AndroidManifest.xml, add android:debuggable="true" to the &lt;application&gt; element.
6\. Build your apk as always ("ant debug"), install it on a device like always ("adb install -r bin/AndroidDemo-debug.apk"). Run it, and use "ndk-gdb" to attach to your running application process.

## AndroidManifest.xml 

**(If you use our [Build tool] for packaging, the AndroidManifest.xml is managed for you. You don't need to read this. :)**

While FPC handles the compilation (your source code -> libxxx.so), the rest of the building process is handled using the normal Android SDK tools. This means that you still need an Android project directory, with "AndroidManifest.xml" file inside. You can can start your new project from scratch, or copy and adjust files from our android_demo. You need AndroidManifest.xml, res/values/strings.xml (of course remember to adjust it, you **have** to change the package URL to your own, and android.app.lib_name, and adjust title in res/values/strings.xml).

See [Android documentation](http://developer.android.com/) for instructions how to add a custom icon to your application, how to sign the application with a relase key, how to upload it to Google Play and much more :)

We use OpenGLES 2.0, and (available since Android 2.3) NativeActivity and EGL. These requirements have to be mentioned in your "AndroidManifest.xml" file.

In your AndroidManifest.xml, make sure you have

~~~~
<manifest>
  <uses-sdk android:minSdkVersion="9" />
  <uses-feature android:glEsVersion="0x00020000" />
  ...
</manifest>
~~~~

The NativeActivity also requires special declarations inside AndroidManifest.xml, look at android_demo/ sample AndroidManifest.xml.

## Notes about compiling with hard floats (-CfVFPV3)

**(If you use our [Build tool] for compilation, this option is automatically used. You don't need to read this. :)**

The compiler flag -CfVFPV3 is necessary to enable hardware floats, this way the engine works much faster. It is possible to compile and use our programs without -CfVFPV3 (in which case make sure you use FPC standard units also compiled without -CfVFPV3), things will work, they will just be much slower. E.g. on "Darkest Before the Dawn" ( http://castle-engine.sourceforge.net/darkest_before_dawn.php ) loading time drops from 6 (hard floats) to 36 (no hard floats), and frames per second during game drop from 40 (hard floats) to 10 (no hard floats).

To summarize: you don't *have* to, but we really strongly advice using hard floats (-CfVFPV3). Be sure to compile both FPC standard units and engine units with -CfVFPV3 turned on.

Once everything is installed, you basically compile your projects just by "ppcrossarm -Tandroid -CfVFPV3 <standard options>". And then use Android tools to pack your library into an application you can distribute (.apk). Use our compilation and deployment scripts as examples.

Note that **every unit has to be compiled with -CfVFPV3** (hard floats). It is especially important to remember it when compiling packages from Lazarus, since they also depend on standard Lazarus "fcllaz" package, which does not by default get compiled with -CfVFPV3.

It's definitely easiest to just add

~~~~
#ifdef ANDROID
-CfVFPV3
#endif
~~~~

to your fpc.cfg. This will automatically make everything compiled for Android (from Lazarus or from command-line) use -CfVFPV3. Otherwise, you will have to modify packages like "fcllaz" to add -CfVFPV3 to compilation options on Android.
