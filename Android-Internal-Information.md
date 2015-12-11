Some Android information that is probably useless for 99% of developers. **This is useful only if you really, really want to compile an Android project without the help of our [Build tool](Build tool)**. In 99% of cases, you should use our [Build tool](Build tool) to compile and package your project on Android as easily as possible.

* [Alternative way to setup ndk-gdb manually](#alternative-way-to-setup-ndk-gdb-manually)
* [AndroidManifest.xml](#androidmanifestxml)
* [Notes about compiling with hard floats (-CfVFPV3)](#notes-about-compiling-with-hard-floats--cfvfpv3)

# Alternative way to setup ndk-gdb manually

If you don't use our [Build tool](Build Tool) for compilation, instead creating Android project manually, then you need to follow more manual way to create a debuggable apk. 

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

# AndroidManifest.xml 

**(If you use our [Build Tool](Build Tool) for packaging, the AndroidManifest.xml is managed for you. You don't need to read this. :)**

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

# Notes about compiling with hard floats (-CfVFPV3)

**(If you use our [Build Tool](Build Tool) for compilation, this option is automatically used. You don't need to read this. :)**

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
