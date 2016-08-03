Together with the engine we include a tool "castle-engine" to help with building and packaging your programs for various platforms (standalone, mobile, web browser...).

* [Quick installation instructions](#quick-installation-instructions)
* [Quick usage instructions](#quick-usage-instructions)
* [Creating and using the manifest file for your projects](#creating-and-using-the-manifest-file-for-your-projects)
* [Commands supported by the castle-engine tool](#commands-supported-by-the-castle-engine-tool)
  * [create-manifest](#create-manifest)
  * [compile](#compile)
  * [package](#package)
  * [install](#install)
  * [run](#run)
  * [package-source](#package-source)
  * [clean](#clean)
  * [simple-compile](#simple-compile)
  * [auto-generate-textures](#auto-generate-textures)
  * [auto-generate-clean](#auto-generate-clean)
* [CastleEngineManifest.xml file](#castleenginemanifestxml-file)


Quick installation instructions
====

1. **Download** [Castle Game Engine](http://castle-engine.sourceforge.net/engine.php)

2. **Compile** castle-engine tool:
  - By command-line: just execute the script <tt>castle_game_engine/tools/build-tool/castle-engine_compile.sh</tt> 
  - Alternatively, by Lazarus: 
    1. Open in Lazarus the package <tt>castle_game_engine/packages/castle_base.lpk</tt> and press "Compile" button in the package window.
    2. Then open in Lazarus the project <tt>castle_game_engine/tools/castle-engine.lpi</tt> and use "Compile" command (in the "Run" menu).

3. **Make <tt>castle-engine</tt> binary available on environment variable $PATH**. The goal is to be able to execute <tt>castle-engine</tt> from command-line comfortably. Either extend your $PATH to include <tt>..../castle_game_engine/tools/build-tool/</tt> directory, or move the <tt>castle-engine\[.exe\]</tt> to some directory that is already part of your $PATH.

4. To compile projects using the build tool, **it must also be able to find the engine (either in source or compiled form)**:

  - One option, advised, is to define an environment variable $CASTLE_ENGINE_PATH to indicate a directory that contains <tt>castle_game_engine</tt> or <tt>castle-engine</tt> directory (with engine sources). This way sources of our engine will be automatically used (and recompiled when necessary, which is also cool for developing engine modifications).

    For example, on Unix, you could put this in your <tt>~/.bashrc</tt> file:

    ~~~~
    export CASTLE_ENGINE_PATH=$HOME/sources/castle_game_engine/
    ~~~~

    On Windows, you can define environment variable in the "Advanced" section of the system properties in the control panel. Google to find an exact instructions for your Windows version, if unsure.

  - Alternative is to specify within your FPC configuration file (<tt>fpc.cfg</tt>, see [here if you don't know where to find it](http://www.freepascal.org/docs-html/user/usersu10.html)) the directory where you store the compiled units of our engine (<tt>\*.ppu</tt>, <tt>\*.o</tt> files). Specify them in <tt>fpc.cfg</tt> using the <tt>-Fu</tt> option. This assumes that you compiled the engine earlier, e.g. using "make" in <tt>castle_game_engine</tt> (or because the compiled engine units are already installed by the Debian package).

Quick usage instructions
====

Open a terminal (command-line), and enter the directory containing <tt>CastleEngineManifest.xml</tt> file. This is the main project directory.

Run this command to compile the project (for the current operating system and processor):

~~~~
castle-engine compile
~~~~

Run this to compile and also package (again, for the current operating system and processor):

~~~~
castle-engine package
~~~~

By default we compile in release mode. Use option <code>--mode=debug</code> to compile a debug version (slower, but more friendly for various debuggers).

That's it, you can now use our "build tool" to easily compile and package your games for various platforms:) Read on to learn about more useful commands of the build tool.


Creating and using the manifest file for your projects
====

Create a <tt>CastleEngineManifest.xml</tt> file in your project's directory. You can use the sample below as a reference/example. You can create an trivial starting <tt>CastleEngineManifest.xml</tt> file by executing <tt>castle-engine create-manifest</tt>. The **manifest file describes your project's name, source code**, what files to include in the package and such.

Then you **call <tt>castle-engine</tt> from within your project's directory** (or any subdirectory, we automatically look for <tt>CastleEngineManifest.xml</tt> in parent directories) **to quickly compile, package and clean the project**. See the description of command-line parameters to <tt>castle-engine</tt> below. The tool is integrated with our engine, so it can automatically compile the code correctly, and package it following our usual conventions. The data for the game is automatically packaged. On Windows the required DLL files are automatically included (see also the description of &lt;dependencies&gt; in <tt>CastleEngineManifest.xml</tt>). On Android the required Java wrappers and libraries are automatically used.

Special file/directory names:

 * The <code>data</code> subdirectory of the project, if found, is used for game data. It is automatically included in the game package for all platforms. It is accessible at runtime using <code>ApplicationData('xxx.png')</code> function, it returns URL pointing to the <code>xxx.png</code> file within data.

  We filter out some common development files like <tt>\*.xcf</tt> and <tt>\*.blend\*</tt> from the data. See also &lt;include&gt; and &lt;exclude&gt; directives (in <tt>CastleEngineManifest.xml</tt>) to add/remove specific files from the package. These allow to add/remove files both inside and outside of data.

 * The <code>data/material_properties.xml</code> file, if found, is assumed to be used for [material properties configuration](http://castle-engine.sourceforge.net/creating_data_material_properties.php). The subcommand <tt>castle-engine auto-generate-textures</tt> will use it to know which textures should be compressed and downscaled. At runtime, load this file to MaterialProperties.URL to actually use the compressed and downscaled versions.

Note that *using the build tool is optional*. The [Castle Game Engine](http://castle-engine.sourceforge.net/engine.php) is just a set of Object Pascal units. You can use them in your programs, and compile/package the final program/library however you like. You can directly use Lazarus or command-line FPC to compile your game, and it's a sufficient approach when you develop a standalone game --- since the compiler generates a working executable that you simply run. And you can distribute it however you like.

However, using the build tool is nice to automate some tasks. For example, in case of Android and iOS, "building and packaging" is not a trivial process --- after compiling there are some steps you have to follow to get a final package that you can distribute to install/run your program. The build tool does it for you automatically, **for example it can create fully-working Android apk, you only provide your Pascal source code**.

Main advantages of using the build tool:

* It can trivially easy package your game for Android. Once your code compiles for Android, packaging it to a production-ready xxx.apk file (that you can distribute freely, e.g. upload on Google Play) is trivial, just call "castle-engine package --os=android --cpu=arm". It can also package to a debuggable apk, that can be inspected with debuggers based on "gdb".
* It also takes care of resources (with icon, version information, manifest) on Windows.
* It can also compile and package your game for desktop operating systems like Linux and Windows. This is comfortable, making sure that the same compilation options and the same packaging rules (what to include / what to exclude) are used when packaging your game for all targets.

Commands supported by the castle-engine tool
====

create-manifest
----

Create <tt>CastleEngineManifest.xml</tt> file if it does not exist yet, guessing the project name based on directory name. You can use this <tt>CastleEngineManifest.xml</tt> as a starting point.

compile
----

Compile the project, with the syntax options and optimizations suggested for programs using our engine. Remember that this is not the only possible way to compile programs using our engine (for example, many people just compile using Lazarus, which is very fine if you simply create desktop games).

By default we compile for your current OS (operating system) and processor, so if you're on 32-bit Windows -> you will compile a 32-bit Windows binary, if you're on 64-bit Linux -> you will compile a 64-bit Linux binary and so on. You can use <code>--os</code> and/or <code>--cpu</code> options to cross-compile. Underneath, proper cross-compilation options will be passed to FPC.

Use <code>--mode=debug</code> or <code>--mode=release</code> or <code>--mode=valgrind</code> for a specific compilation mode. By default, it is "release". The "valgrind" mode is for profiling (speed, memory usage) using the excellent [Valgrind tool](http://valgrind.org/).

Use <code>--plugin</code> to compile a web browser plugin.

In all cases, your programs will be compiled with the same FPC options as engine units, which means that we suggest ObjFpc syntax mode, and we turn the same optimizations as for the engine core.

package
----

Do "clean", then "compile" (unless --assume-compiled present), then create an installable package with your application.

Use <code>--cpu</code> and <code>--os</code> options to specify target operating system/processor (by default, we package for current standalone platform).

* For the standalone platforms, right now we package to a simple zip / tar.gz archive containing the executable, libraries and data.
* For the Android (when <code>--os=android --cpu=arm</code>), we create a complete apk with your application, ready to be installed and uploaded to Google Play!

Note that the "packing" sometimes requires that the build tool can find it's <tt>data</tt> directory (for external libraries, for Android project templates and so on). If you have the engine sources, the easiest way is to define environment variable $CASTLE_ENGINE_PATH to indicate a directory that contains <tt>castle_game_engine</tt> or <tt>castle-engine</tt>. Otherwise make sure that the build tool "data" is installed correctly --- on Windows is should be alongside the castle-engine.exe file, on Unix is can be in system-wide location <tt>/usr/local/share/castle-engine</tt> or <tt>/usr/share/castle-engine</tt> .

You can use <code>--mode=xxx</code> option when packaging, just like when compiling. Use <code>--mode=debug</code> or <code>--mode=release</code> for a specific compilation mode. By default, it is "release". You can use <code>--mode=debug</code> to package a debug release, which may be useful to distribute to users interested in beta-testing. 

In some cases, the <code>--mode</code> also affects the packaging wrapper. For example, on Android, a *debug apk* is marked as "debuggable" (using ndk-gdb). Also, only a *debug apk* may use a debug signing key (our build tool will automatically fallback from *release apk* to *debug apk* if you did not provide a [release key in AndroidAntProperties.txt](https://github.com/castle-engine/castle-engine/wiki/Android-FAQ#signing-a-release-apk)).

install
----

Install the application created by previous "package" call.

Use --cpu and --os options to specify target operating system/processor (by default, we install for current standalone platform).

* This is useful when OS is "android", it installs and runs the apk package created by previous "package" call for Android. Useful for quick testing of your app on a device connected through USB. Note: it's best to first test do you see your device using SDK tools, for example execute <tt>adb devices</tt> and see is your device listed.

* Use --plugin to install a web browser plugin. We install the compiled plugin such that it should be visible by all web browsers supporting NPAPI. (On Windows, this means installing proper registry entries. On Unix, it means copying the library to special directory.)

run
----

Run the application.

As usual, use --cpu and --os options to specify target operating system/processor (by default, we run the normal (exe) application on a current standalone platform).

On some platforms, it requires packaging and installing the application first. This applies to Android: we install and run on a device connected through USB. Use the "package" and "install" commands before this.

On other platforms (e.g. standalone Windows, Linux, Mac OS X...), this simply runs the last compiled application. So just "compile" the application first.

For example, on Android you can package and install and run your application like this:

~~~~
castle-engine package --os=android --cpu=arm
castle-engine install --os=android --cpu=arm
castle-engine run --os=android --cpu=arm
~~~~

You can specify parameters to pass to the application after the special "--" parameter. For example,

~~~~
castle-engine run -- --debug-log
~~~~

This will run your application with command-line parameters <code>--debug-log</code>. In your application, you can read them with the help of CastleParameters unit. The parameters are only supported by the command-line applications, they are ignored in other environments (e.g. there's no way to pass them to an Android application).

package-source
----

Package source code, which means just to package whole project directory (cleaned up first).

It creates xxx-VERSION-src.tar.gz archive, with VERSION obtained following the &lt;version&gt; element in the manifest.


clean
----

Clean compilation and packaging temporary stuff. This does *not* remove final packaging files.


simple-compile
----

Compile the Object Pascal file (unit/program/library) given as a parameter. This does not handle the Castle Game Engine projects defined by CastleEngineManifest.xml files. It merely calls "fpc" with proper command-line options for units/programs/libraries using our engine.

Use this instead of "compile" only if there's some good reason you don't want to use CastleEngineManifest.xml to manage your project.


auto-generate-textures
----

Create GPU-compressed versions of textures, and downscaled textures, for the textures mentioned in &lt;auto_generated_textures&gt; inside the file <code>data/material_properties.xml</code>. Such GPU-compressed and downscaled textures can then be automatically used in your application. See http://castle-engine.sourceforge.net/creating_data_material_properties.php for instructions how to use it and example <code>data/material_properties.xml</code>.

If the output textures are already created, they are updated only if the output timestamp is earlier than input. This usually allows to automatically do only the necessary work, similar to how Makefiles operate. To force recreating all textures, just call "auto-generate-clean" first.


auto-generate-clean
----

Clear "auto_generated" subdirectories. They should contain only the output created by "auto-generate-textures" target. In the future, it is possible that more things will be placed there (for example, modern GPUs allow mesh data compression).


CastleEngineManifest.xml file
====

~~~~xml
<?xml version="1.0" encoding="utf-8"?>

<!-- The "name" attribute below is required, it is the name of your game.
     It determines the names of various output files/packages of your game.
     It should not contain spaces or non-ASCII characters.
     It's best to also specify it as OnGetApplicationName inside your code
     (see examples).

     The "caption" (optional, by default equal to name) is the
     user-visible game title. Here you can use spaces,
     any special characters and so on.

     The "qualified_name" is optional (by default equal to "unknown." +<name>).
     It uniquely identifies your game for some purposes (right now: for Android
     application store, like Google Play store).
     Convention is to base this on the website address of your project.
     For example, for game hosted on
     http://castle-engine.sourceforge.net/castle.php ,
     a sensible qualified name would be "net.sourceforge.castleengine.castle".
     Note that this is just a convention, the only important fact is to make
     this string really unique.
     Note that some special characters (like dash) should be avoided, to make
     parts of it suitable as Java identifiers. Don't worry, you will get an error
     in case your name is invalid.
     This is right now used only for Android packaging.

     The "executable_name" attribute is optional (by default just equal
     to "name"), it determines what binary to put into package
     for standalone platforms. Extension, like ".exe" on Windows,
     will be appended automatically, so don't put it here.

     The "standalone_source" and "android_source" are optional,
     indicating the main file for standalone/Android targets.

     The "screen_orientation" nay be "any" (default), "landscape", "portrait".
     It determines desired screen orientation on devices that support it,
     e.g. on Android.

     The "author" is the author and/or company name, used wherever possible
     in the information recorded in the final package.

     The "android_project" is an optional subdirectory holding the customized
     Android project files.
     - It's used as a base of the Android project.
       The Android package will be created inside.
     - Usually it's better to customize your Android project using the
       https://github.com/castle-engine/castle-engine/wiki/Android-Project-Components-Integrated-with-Castle-Game-Engine ,
       but sometimes this is useful too.
     - Existing files will not be overwritten.
       Note that "clean" command will not clean this project in this case.
       It's your responsibility to clean it when/how you need.
     - Note that you can use Eclipse (or Android Studio) to edit 
       the package code, just like a regular Android Java project.
-->

<project name="my_game"
  caption="My Game Title"
  qualified_name="net.domain.my.my_game"
  executable_name="my_game"
  standalone_source="code/my_game.lpr"
  android_source="code/my_game_android.lpr"
  android_project="android_application/"
  screen_orientation="any"
  author="My Name">

  <!-- Optional program's version.

       value can be any string representing your version.
       We advise, but not require, to use MAJOR.MINOR.RELEASE format for 
       version numbers, with all components being simple integer numbers.
       But this is not required in any way.

       code (optional, default 1) is a positive integer number specifying 
       the version as a single number that *always grows*. This may be used 
       by some platforms (like Android) to compare your applications versions 
       (the string version in "value" attribute is then used only to display 
       to user; internally, the numeric "code" determines the order).
  -->
  <version value="1.0.0" code="1" />

  <!-- Optional icon in various formats.
       Each platform will use the most suitable icon format and size.
       For now, Windows will use the .ico version,
       and Android will use any version readable by our engine (like .png or .jpg).
       We take care to use the best icon format in the best possible way,
       resizing it with good quality if necessary, and so on.
  -->
  <icons>
    <icon path="icon.svg" />
    <icon path="icon.png" />
    <icon path="icon.ico" />
  </icons>

  <!-- Optional extra Android information.
    See https://github.com/castle-engine/castle-engine/wiki/Android-Project-Components-Integrated-with-Castle-Game-Engine 
    for a description of project_type, and what components are available.

    - sdk_target sets the Android SDK target platform (default "android-19").
      You must have this version of Android API installed in the Android SDK.
      This is *not* the minimum (or the maximum) Android version you support.

    - min_sdk_version is the minimum supported Android version.
      It is a hard limit on where the application is installable,
      it also limits for which devices it appears in the Google Play store.
      Default is "9", you can only increase it.

    - target_sdk_version decides which Java APIs you can use.
      Default is "18", you can only increase it.
      Currently, target_sdk_version > 22 (Android 6.x) has problems because 
      of missing FPC features (see http://lists.freepascal.org/pipermail/fpc-devel/2015-September/035948.html)
      so don't increase it too high.
      Note that your applications will work on Android >= 6.x without problems,
      they just will not use some new Android 6.x features related to permissions.
  -->
  <android project_type="integrated" sdk_target="android-19">
    <google_play_services app_id="123456" />
  </android>

  <!-- Dependencies is an optional list of project external requirements.

       Right now, this is simply used to automatically package appropriate
       .dll files with project's Windows build. Make sure that environment
       variable $CASTLE_ENGINE_PATH is defined and points to a directory that
       contains external_libraries subdirectory, you can get it from
       http://svn.code.sf.net/p/castle-engine/code/trunk/external_libraries/

       As an example, below we list all possible dependency names.

       Note that some dependencies are also automatically detected when we find
       a data/ subdirectory with some specific files (for example, .png file
       will automatically cause "Png" dependency).
       So often you don't need to worry about specifying dependencies explicitly.

       Note that dependencies of dependencies (e.g. "Png" requires "Zlib")
       are automatically handled, don't worry about them.
  -->
  <dependencies>
    <dependency name="Freetype" /> <!-- freetype library, to read font files like .ttf -->
    <dependency name="Zlib" /> <!-- zlib, to read .gz files -->
    <dependency name="Png" /> <!-- libpng, to read .png files -->
    <dependency name="Sound" /> <!-- sound library (OpenAL) -->
    <dependency name="OggVorbis" /> <!-- vorbisfile and related libraries
                                         to read OggVorbis compressed audio -->
  </dependencies>

  <!-- An optional list of what to include in the package.
       By default, we include the data/ subdirectory, excluding some files known
       to be useful only for development, currently: *.xcf (GIMP), *.blend* (Blender),
       *~ (backup files from various applications).

       You can list additional files/directories to include or exclude.

       <include> adds given files to the package.
       It is treated like a subdirectory (relative to project directory)
       followed by a mask (with wildcards * and ?).
       We include the files matching the mask within the given subdirectory,
       possibly recursive (if recursive="True").

       <exclude> excludes files whose whole path
       (relative to project directory) matches given mask.
       You can use wildcards * and ?, where * matches any number of any characters,
       including slash (directory separator).
       For example, use "*.xcf" to exclude all GIMP xcf files.
       Use "data/internal/*" to exclude all files inside data/internal/ subdirectory.
       Use "data/internal/*.xcf" to exclude all GIMP files
       inside data/internal/ subdirectory.

       The order of including and excluding: first we include everything specified,
       then we remove excluded stuff.

       Below are just some examples of including and excluding.

       Note that the packaging script automatically takes care to include
       proper executable, dll files and such, appropriate for OS/CPU.
       So don't worry about them.
  -->
  <package>
    <include path="documentation/*" recursive="True" />
    <include path="README.txt" />
    <include path="COPYING.GPL2.txt" />
    <exclude path="*.xcf" />
    <exclude path="data/internal/*" />
  </package>

  <!-- Optionally, specify additional source code locations.
    These are used to search for units and include files 
    by FPC (-Fi, -Fu options). By default, all of the source code 
    is assumed to be placed in the same directory as main program file 
    (indicated by standalone_source or android_source attributes). -->
  <compiler_options>
    <search_paths>
      <path value="code/subdirectory/"/>
      <path value="code/another_subdirectory/"/>
    </search_paths>
  </compiler_options>
</project>
~~~~