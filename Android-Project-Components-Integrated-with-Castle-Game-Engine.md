<a href="http://castle-engine.sourceforge.net/images/original_size/android-components-icons.png">
<img align="right" src="http://castle-engine.sourceforge.net/images/thumb_size/android-components-icons.png" alt="Android components"></a>

When you use our [[build tool|Build tool]] to package your game for Android, you can easily add *integration components* to the project. They allow to comfortably access various Android services (from Google and other 3rd parties, like ad networks) from your Object Pascal game code using the [Castle Game Engine](http://castle-engine.sourceforge.net/engine.php).

**Table of contents:**

* [Declare project as "integrated"](#declare-project-as-integrated)
* [Components](#components)
  * [google_play_services](#google_play_services)
  * [admob](#admob)
  * [chartboost](#chartboost)
  * [game_analytics](#game_analytics)
  * [giftiz](#giftiz)
  * [google_analytics](#google_analytics)
  * [google_in_app_purchases](#google_in_app_purchases)
  * [google_play_games](#google_play_games)
  * [heyzap](#heyzap)
  * [sound](#sound)
  * [startapp](#startapp)
  * [ogg_vorbis](#ogg_vorbis)
  * [vibrate](#vibrate)
* [Miscellaneous](#miscellaneous)
* [Want more components? It's easy to contribute!](#want-more-components-its-easy-to-contribute)

## Declare project as "integrated"

You need to declare the project type as "integrated" to use any of the components mentioned on this page. Inside the <tt>CastleEngineManifest.xml</tt> file, add this:

~~~~
<android project_type="integrated">
...
</android>
~~~~

Inside the <android> element you will usually add a <components> list, for example like this:

~~~~
<android project_type="integrated">
  <components>
    <component name="google_play_services" />
    <component name="google_play_games">
      <parameter key="app_id" value="XXXX" />
    </component>
    <component name="chartboost" />
  </components>
</android>
~~~~

The allowed values of PROJECT-TYPE are:
* base - No extra integration, the project does not have any Java code at all. Rendering and inputs work 100%, since they don't require anything extra, and it may be enough for many games. This is the default right now.
* integrated - We include extra Java integration code that allows to use Android project components that communicate with Object Pascal code. This opens the door for the components mentioned below.

## Components

### google_play_services

This component allows to include *Google Play Services* library into our Android projects. See https://en.wikipedia.org/wiki/Google_Play_Services . It doesn't provide anything immediately useful for you, but it's required by some other components, in particular by <code>admob</code>, <code>google_play_games</code>, <code>google_analytics</code>.

Requires:
* The core of this component is a closed-source library distributed by Google. You need to install it yourself, by 
  1. Using *Android SDK manager* ("android" tool) and adding *"Extras -> Google Play Services"*.
    * **Beware that the version 30 of the Google Play Services has a known problem.** This sucks a lot, and it's useless for us (and other game engines, see e.g. http://stackoverflow.com/questions/23392115/missing-google-play-services-lib-under-sdk-extras-google-google-play-services , http://answers.unity3d.com/questions/1190674/missing-libraries-in-google-play-services-revision.html , https://code.google.com/p/android/issues/detail?id=210642 ). As a temporary workaround, you need to get an older version of the library from somewhere, e.g. get the https://dl-ssl.google.com/android/repository/google_play_services_8298000_r28.zip and unpack such that you have <code>&lt;android-sdk&gt;/extras/google/google_play_services</code> dir.
  2. Also, if you have a newer Android SDK, install *"Extras -> Android Support Library"*.
    * If you don't see it, then select the checkbox "Obsolete" ad install *"Extras -> Android Support Library (Obsolete)"* install.
    * **Google is crazy and breaks compatibility all the time for this procedure, even Google's own documentation is not up-to-date with the changes usually.** Don't worry about using "obsolete" stuff -- we're working on changing these dependencies, and in the meantime rest assured that almost everyone developing for Android right now is using these "obsolete" libraries too. If something doesn't work, google (this is not related to *Castle Game Engine* at all, and you'll get plenty of help from everyone working on Android) or ask on our [forum](https://sourceforge.net/p/castle-engine/discussion/) . 
  3. Then copy the <code>&lt;android-sdk&gt;/extras/google/google_play_services/libproject/google-play-services_lib/</code> directory to the build tool <code>castle_game_engine/tools/build-tool/data/android/integrated-components/google_play_services/</code>, such that you have <code>.../integrated-components/google_play_services/google-play-services_lib/</code> (see https://developers.google.com/android/guides/setup ). 
  4. Also, if you have the new SDK, copy <code>&lt;android-sdk&gt;/sdk/extras/android/support/v13/android-support-v13.jar</code> to <code>.../integrated-components/google_play_services/libs/</code>. Failure to do this will result in crashes like *java.lang.NoClassDefFoundError: Failed resolution of: Landroid/support/v4/util/ArrayMap* when trying to use some Google classes, for example Google Games API. See [here](like https://github.com/SempaiGames/extension-googleplaygames/issues/17) or [here](http://stackoverflow.com/questions/16621476/package-android-support-v4-util-does-not-exist).
  5. Instead of the last two steps, you can simply run the <code>setup_sdk.sh</code> script in <code>.../integrated-components/google_play_services/</code>, it does the copying for you.

### admob

Enable the AdMob banner and interstitial advertisements. Use CastleAds unit to control them from your Pascal code, with AdNetwork = anAdMob.

Requires:
* Using this component requires using also <code>google_play_services</code>. See their "requirements" for instructions.

### chartboost

Enable the [Chartboost](http://chartboost.com/) ads. Use CastleAds unit to control them from your Pascal code, with AdNetwork = anChartboost.

Requires:
* Using this component requires using also <code>google_play_services</code>. See their "requirements" for instructions.
* The core of this component is a closed-source library distributed by Chartboost. Download it from https://dashboard.chartboost.com/tools/sdk , unpack to some temporary location, and copy the <code>lib/chartboost.jar</code> file from the SDK to the <code>castle_game_engine/tools/build-tool/data/android/integrated-components/chartboost/libs/</code> directory.

### game_analytics

Enable the [Game Analytics](http://www.gameanalytics.com/) analytics of your apps. Use CastleAnalytics unit to control them from your Pascal code.

* Using this component requires using also <code>google_play_services</code>. See their "requirements" for instructions.
* The core of this component is a closed-source library distributed by GameAnalytics. 
  * Download it from https://github.com/GameAnalytics/GA-SDK-ANDROID , place the .jar inside <code>castle_game_engine/tools/build-tool/data/android/integrated-components/game_analytics/libs/</code>.
  * Or just runt the script <code>.../game_analytics/setup_sdk.sh</code> that will download the files for you (using <code>wget</code> under the hood).

### giftiz

Enable the [Giftiz](http://www.giftiz.com/) integration. Your app notifies Giftiz when the user finished a mission inside your game, and Giftiz gives users (real!) gifts. See http://www.giftiz.com/ website for more information, and contact them to get the necessary SDK and partner id.

Use <code>CastleGiftiz</code> unit to easily control the integration from your Pascal code. Send the "mission complete" message to Giftiz by calling <code>TGiftiz.MissionComplete;</code>. Display Giftiz button on top of your game UI using the <code>TGiftizButton</code> UI component.

Requires:
* The core of this component is a closed-source library distributed by Giftiz in their SDK. 
  * Unpack the Giftiz SDK, and copy the <code>GiftizSDKLibrary</code> directory to the <code>castle_game_engine/tools/build-tool/data/android/integrated-components/giftiz</code>, such that you have <code>.../integrated-components/giftiz/GiftizSDKLibrary</code> .
  * Copy the button UI images: from <code>GiftizSDK_1.5.0/Customize/Border_white</code> copy the png files to your game's <code>data/giftiz/</code> subdirectory. There's an alternative set of images in <code>Border_no</code>, and some customization of these images is allowed (see Giftiz SDK for details). Our Pascal integration will automatically load and use these images to display Giftiz button.
* You need to specify Giftiz *partner id* for integration. Initially this is <code>TEST_PARTNER_KEY</code>, and if you're accepted --- Giftiz will send you your real partner id. You declare it in your <code>CastleEngineManifesf.xml</code> file like this:

  ~~~~
<android project_type="integrated">
  <components>
    <component name="giftiz">
      <parameter key="partner_key" value="TEST_PARTNER_KEY" />
    </component>
  </components>
</android>
~~~~

### google_analytics

Enable the [Google Analytics](https://www.google.com/analytics/) analytics of your apps. Use CastleAnalytics unit to control them from your Pascal code.

Requires:
* Using this component requires using also <code>google_play_services</code>

### google_in_app_purchases

In-App Purchases through Google Play, the most popular way to purchase stuff on Android. Use CastleInAppPurchases unit to control them from your Pascal code.

### google_play_games

Enable the [Google Play Games Services](https://developers.google.com/games/services/). Use CastleGooglePlayGames unit in Pascal to initialize and use it, for example to sign-in, *send scores and achievements, view achievements and leaderboards, load and save savegames in the cloud*.

Requires:
* Using this component requires using also <code>google_play_services</code>
* You must create a project in *"Game Services"* section of the *"Google Developer Console"*. This will give you a special "app_id" for your project. In order for the integration to work, you need to specify this app_id in our <tt>CastleEngineManifest.xml</tt>, like this:

  ~~~~
<android project_type="integrated">
  <components>
    <component name="google_play_services" />
    <component name="google_play_games">
      <parameter key="app_id" value="PASTE-APP-ID-HERE" />
    </component>
  </components>
</android>
~~~~

  After this, you need to call from Pascal code <code>GooglePlayGames.Initialize</code> to connect to *Google Play Games* when you want (usually, at the beginning of your game: from <code>TCastleApplication.OnInitializeJavaActivity</code>).

### heyzap

Enable the Heyzap https://www.heyzap.com/ advertisements. Use CastleAds unit to control them from your Pascal code, with AdNetwork = anHeyzap.

Requires:
* The core of this component is a closed-source library distributed in Heyzap SDK.
  * Download the SDK from https://developers.heyzap.com/docs/android_sdk_setup_and_requirements (select in *Step 1* whether you want to use beta or not, and then in *Step 2. Download the SDK* click on SDK link).
  * Unzip the SDK to a temporary location.
  * Copy the jar file from SDK <code>android-sdk/heyzap-ads-sdk.jar</code> into <code>castle_game_engine/tools/build-tool/data/android/integrated-components/heyzap/libs/heyzap-ads-sdk.jar</code>.

*Optional notes to use Heyzap mediation:* You can use Heyzap integration (SDK) to get ads from *many* ad networks --- not only from Heyzap own network, but also from AdMob, Chartboost and many more. To do this, you will need to setup the integration in your Heyzap dashboard. Also you will need to follow the instructions on https://developers.heyzap.com/docs/android_sdk_setup_and_requirements to add additional networks SDKs. Select the additional networks on that page, and follow the instructions:
  * Usually, Heyzap docs will instruct you to download some additional SDK with a .jar file. Do as it says, and unpack the .jar file into the <code>..../integrated-components/heyzap/libs/</code> directory, alongside the Heyzap jar.
  * Make the necessary modifications in the <code>..../integrated-components/heyzap/AndroidManifest.xml</code>. Make sure it contains only (and exactly!) the activities/permissions that Heyzap docs show you.
  * *Note for AdMob*: Using AdMob requires that you also use "google_play_services" component. No extra SDK or jar is necessary, just follow the instructions at [google_play_services](#google_play_services) to add it to your project.
  * *Note*: when you use Heyzap to integrate with some 3rd-party ad network (for example with Chartboost), then you *should not* add a component in CastleEngineManifest.xml to also directly interact with this network (in this example "chartboost"). That is: *include **only** the heyzap component in CastleEngineManifest.xml*. Otherwise the SDK underneath (like chartboost) will be initialized and handled by two code paths (one directly in our Java code, and one inside Heyzap jar), which can lead to various troubles.
  * To test your integration, call <code>TAds.StartTestActivity(anHeyzap)</code> in your Pascal code. This will show a special activity where you can test whether the connection with your 3rd-party networks works OK. Optional, but highly suggested!

### sound

Enable the sound component on Android. *There is no need to include this component explicitly*, it is automatically added if your game depends on a sound library. Which in turn may be done by declaring <code>&lt;dependency name="Sound" /&gt;</code> in <code>CastleEngineManifest.xml</code> (see [build tool](https://sourceforge.net/p/castle-engine/wiki/Build tool/) docs), but usually it's automatically detected when the build tool notices a sound file inside your data.

### startapp

Enable the [StartApp](http://startapp.com/) ads. Use CastleAds unit to control them from your Pascal code, with AdNetwork = anStartApp.

* The core of this component is a closed-source library distributed by StartApp.
  * Download the SDK from http://s3.startapp.com.s3.amazonaws.com/Resource/SDK_TEMP/Android-InApp%20SDK-InApp-3.2.2.zip . The original page where this is linked in in your StartApp publisher panel ( https://portal.startapp.com/ ) in *Resource Center* section.
  * Unzip the StartApp SDK to a temporary location.
  * Copy the file <code>StartAppInApp-3.2.2.jar</code> from the SDK into <code>castle_game_engine/tools/build-tool/data/android/integrated-components/startapp/libs/StartAppInApp-3.2.1.jar</code>.

### ogg_vorbis

Enable the OggVorbis sound format on Android.

*There is no need to include this component explicitly*, it is automatically added if your game depends on "OggVorbis". Which in turn is automatically detected when the build tool notices an <code>.ogg</code> file inside your data, although it can also be explicitly requested by declaring <code>&lt;dependency name="OggVorbis" /&gt;</code> in <code>CastleEngineManifest.xml</code> (see [build tool](https://sourceforge.net/p/castle-engine/wiki/Build tool/) docs).

In effect, loading OggVorbis sound files in your Android games *just works* -- you only need to make sure your project type is set to "integrated".

We use very fast open-source OggVorbis implementation called *Tremolo*, see https://github.com/michaliskambi/tremolo-android . You can compile *Tremolo* in low-precision mode (`libtremolo-low-precision.so`) to get more efficiency (decoding will be faster, less CPU hungry), although then the quality is quite horrible in my tests.

Note that on Android, the sound engine (with OpenAL underneath) has to be paused / resumed when user switches between applications. If you play some music, and you want resuming to start it again --- you need to register you callback on SoundEngine.OnOpenClose to handle this situation. If you play music using TMusicPlayer, this is taken care of automatically.

### vibrate

Allows to vibrate the device. Use the <code>Vibrate</code> procedure from <code>CastleOpenDocument</code> unit to cause vibration from Object Pascal code.

## Miscellaneous

Merely declaring the project type as "integrated" also gives you:

* immersive mode (true full-screen) on newer Android devices,
* opening of URLs and sharing text and links. This is done using CastleOpenDocument unit in Pascal.

## It's easy to add more components!

It's very easy to add your own Android components, if you need to integrate with some Android library not covered above. Simply create your component Java+manifest code inside the <code>castle_game_engine/tools/build-tool/data/android/integrated-components/xxx/</code> directory. The files there are copied to the final Android project, expanding macros inside. Most of the files are simply copied (but without overwriting), but some files are merged in a special way:

* <code>AndroidManifest.xml</code> of each component is merged with the main AndroidManifest.xml in a smart way, only adding the new permissions and new elements/attributes inside the <application>.
* <code>Android.mk</code>, <code>project.properties</code> and <code>custom-proguard-project.txt</code> files are merged, by simply appending components to the main file.
* Each component may also insert a snippet of Java code to the <code>MainActivity.java</code> file. This is typically used to initialize the component-specific Java class, like

  ~~~~
  components.add(new ComponentStartApp(this));
  ~~~~

When developing new components, it's a good idea to to package your games with <code>--verbose --leave-temp</code> command-line parameters, like

~~~~
castle-engine package --os=android --cpu=arm --verbose --leave-temp
~~~~

This allows to inspect (in a temporary directory that is listed in the output) what the final, merged project looks like.

To communicate with the components from the Object Pascal code, use the <code>CastleMessaging</code> unit. Our units like <code>CastleAds</code> or <code>CastleGooglePlayGames</code> are simply thin "wrappers" using <code>CastleMessaging</code> unit under the hood --- see at their sources to know how it works! A detailed explanation is also available in this forum post: https://sourceforge.net/p/castle-engine/discussion/general/thread/2f5db061/#8c9b .
