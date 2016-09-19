The <code>CastleEngineManifest.xml</code> file is used by the [Build Tool](Build Tool) to know how to build and package your games (or any other projects using the *Castle Game Engine*). It should be present at the top-level directory of your project.

When you create a new project, you can generate a new manifest file by running <code>castle-engine create-manifest</code>. Or just manually create a new <code>CastleEngineManifest.xml</code> file, using the samples on this page. It's a trivial XML file, just edit it using your favorite text editor:)

* [Simplest example](#simplest-example)
* [Example of a larger manifest file (including the Android-specific information)](#example-of-a-larger-manifest-file-including-the-android-specific-information)
* [Complete example, with comments](#complete-example-with-comments)

Simplest example
===

This is the simplest example manifest:

~~~~xml
<?xml version="1.0" encoding="utf-8"?>
<project name="my-cool-game" standalone_source="my_cool_game.lpr">
</project>
~~~~

The <code>standalone_source</code> value must point to an existing source file to compile the project for desktop platforms (Windows, Linux, MacOSX...). An example is below.

When compiling, the resulting executable file name is derived from the project <code>name</code> (in this case: <code>my-cool-game</code>). So it's <code>my-cool-game.exe</code> on Windows and just <code>my-cool-game</code> on Unix.

The project name is also used for other things:
 * When packaging the project (by the <code>castle-engine package</code>), the archive names are derived from it. For example, packaging the project for Linux (64-bit architecture, x86_64) will result in <code>my-cool-game-linux-x86_64.tar.gz</code> filename.
 * In some cases we assume that the <code>ApplicationName</code> function (from the standard FPC <code>SysUtils</code> unit) returns the same project name at runtime. It's never strictly necessary, but it is helpful e.g. for Android logging (where we need to filter the logs by project name). Therefore, it's advised to assign in your source code the <code>OnGetApplicationName</code> callback, and make sure it returns the same thing as project name. See the example below, and the FPC documentation about [ApplicationName](http://www.freepascal.org/docs-html/rtl/sysutils/applicationname.html) and [OnGetApplicationName](http://www.freepascal.org/docs-html/rtl/sysutils/ongetapplicationname.html) .

For example, place these contents in the <code>my_cool_game.lpr</code> file:

~~~~pascal
uses SysUtils, CastleWindow;

function MyGetApplicationName: string;
begin
  Result := 'my-cool-game';
end;

var
  Window: TCastleWindow;
begin
  OnGetApplicationName := @MyGetApplicationName;
  Window := TCastleWindow.Create(Application);
  Window.OpenAndRun;
end.
~~~~

Congratulations, you have created a game:) Now you can compile the project by running this on the command-line:

~~~~
castle-engine compile
~~~~

Then you can run it by simply executing the file <code>my-cool-game.exe</code> on Windows or <code>./my-cool-game</code> on Unix. Or you can run this:

~~~~
castle-engine run
~~~~

You can also package the project by <code>castle-engine package</code>, package source by <code>castle-engine package-source</code> and do everything else mentioned in the [Build Tool](Build Tool) documentation:) To learn how to write games, follow our [Castle Game Engine tutorial](http://castle-engine.sourceforge.net/tutorial_intro.php).

Example of a larger manifest file (including the Android-specific information)
===

Sooner or later, you may want to add more information about your project. It is used when packaging your project in various formats. Note that everything has sensible default values anyway.

Example information that can be expressed in the manifest file:

 * icon (various alternative formats possible),
 * version number (on some platforms, the version numbers are not only displayed; they are also used to signal possible upgrades to user; in particular, on Android platform, the version numeric "code" should always be increasing),
 * author,
 * screen orientation (for mobile devices; by default, all orientations are OK, and they can change at runtime),
 * additional Android components (to integrate 3rd party services into your game, like Google Play Games; see [Android Project Components Integrated with Castle Game Engine](Android Project Components Integrated with Castle Game Engine) for more information).

Below is a sample project manifest with more information:

~~~~xml
<?xml version="1.0" encoding="utf-8"?>
<project name="my-cool-game"
  standalone_source="my_cool_game_standalone.lpr"
  android_source="my_cool_game_android.lpr"
  caption="My Cool Game"
  author="My Cool Game Company"
  qualified_name="org.mycoolcompany.my.cool.game"
  screen_orientation="landscape">
  <version value="1.0" code="1" />
  <icons>
    <icon path="icon.png" />
  </icons>
  <android project_type="integrated">
    <components>
      <component name="vibrate" />
    </components>
  </android>
</project>
~~~~

Complete example, with comments
===

Finally, this is the example of a most complete manifest file, with detailed documentation for every attribute:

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
