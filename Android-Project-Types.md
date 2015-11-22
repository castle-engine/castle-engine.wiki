When you use our build tool [build tool](https://sourceforge.net/p/castle-engine/wiki/Build tool/) to package your game for Android, you can choose an Android project type that will be created. This allows to easily add integration with various external libraries/services to your project!

Remember that all project types result in creating an Android *apk file* that is *ready to use*. It can be installed on your phone directly (through USB, or by copying the apk file to your phone --- just click apk on the phone to install) or distributed through Google Play or other stores.

##### Table of contents:
1. [Usage](#usage)
2. [Project types](#project_types)
  1. [base](#base)
  2. [simple](#simple)
  3. [integrated](#integrated)
    1. [Google Play Games - special notes](#integrated_google_play_games)
    2. [Plans: componentize more](#integrated_todo)
3. [Customizing more](#more)

<a name="usage"/>
## Usage

You declare the project type inside the <tt>CastleEngineManifest.xml</tt> file, by adding this inside:

~~~~
<android project_type="PROJECT-TYPE" />
~~~~

The allowed values of PROJECT-TYPE are:
* base
* simple
* integrated

<a name="project_types"/>
## Project types

<a name="base"/>
### base

Default Android project type, and recommended for the beginning. Things work out-of-the-box, but you get no extra integration with *Google Play Services*, *in-app purchases* or other external Android libraries. This is the simplest Android project with no Java code at all.

Note: Possibly the default project type will change to "simple" in next releases.

<a name="simple"/>
### simple

Includes a basic minimalistic Java code. The advantages:

- It can load "openal" library (for sound and music) correctly. Be sure to use this project type (or "integrated", but *not* "base") if you want to play sound on Android.

- It will work with Amazon AppStore. Otherwise, the automatic checker of Amazon AppStore rejects the apk without any Java code (this is a limitation of Amazon AppStore that may disappear some day, it doesn't seem like they did it deliberately).

- It's also a good starting point for your own customization of an Android project. Use <tt>--verbose --leave-temp</tt> command-line options of the build tool to get a skeleton project, and use android_project element in CastleEngineManifest.xml (it's all explained in the [build tool docs](https://sourceforge.net/p/castle-engine/wiki/Build tool/)) to manage your own Android project.

<a name="integrated"/>
### integrated

The "full" version of an Android project, which includes ready, tested integration with various external APIs:

* *Google Play Game Services*. Use CastleGoogleGames unit in Pascal to initialize and use it, for example to sign-in, *send scores and achievements, view achievements and leaderboards*... The feature overview is on https://developers.google.com/games/services/ .
* *In-App Purchases* using Google Play. Use CastleInAppPurchases unit to control them from your Pascal code.
* *Ads* using AdMob, Chartboost (http://chartboost.com/) and/or StartApp (http://startapp.com/). Use CastleAds unit to control them from your Pascal code.
* *Analytics* using Google Analytics (https://www.google.com/analytics/) and/or Game Analytics (http://www.gameanalytics.com/). Use CastleAnalytics unit to control them from your Pascal code.
* Smaller nice stuff: opening of URLs, sharing text and links, vibrating the device. This is accessed using CastleOpenDocument unit in Pascal.

Note that this integration needs to use some non-open-source libraries. Most of the libraries mentioned in the above list are not open-source, unfortunately. At least they are free to use in your Android applications.

<a name="integrated_google_play_games"/>
#### Google Play Games - special notes

*Google Play Games* integration is a part of *Google Play Services* library. See https://en.wikipedia.org/wiki/Google_Play_Services#Google_Play_Game_Services .

To use them, you must create a project in *"Game Services"* section of the *"Google Developer Console"*. This will give you a special "app_id" for your project. In order for the integration to work, you need to specify this app_id in our <tt>CastleEngineManifest.xml</tt>, like this:

~~~~
<android project_type="integrated">
  <google_play_services app_id="PASTE-APP-ID-HERE" />
</android>
~~~~

After this, you need to call from Pascal code <tt>GooglePlayGames.Initialize</tt> to connect to *Google Play Services* when you want (usually, at the beginning of your game: from <tt>TCastleApplication.OnInitializeJavaActivity</tt>).

<a name="integrated_todo"/>
#### Plans: componentize more

Right now, the Android Java bridge contains all these integrations compiled-in, just not initialized at the start. (You only initialize them from Pascal code.) In the future, we will make this more "componentized", you will be able to choose the particular integration components to be compiled-in. This in particular depends on YOUR contributions! If we will see many people wanting to contribute integration with library X or Y, we'll make a system to include such integrations more seamlessly into the build-tool! So please submit comments and code patches!:)

<a name="more"/>
## Customizing more

Note that, regardless of PROJECT-TYPE, you can also specify the android_project location at root element of CastleEngineManifest.xml. This allows you to write custom manifest and/or Java code, it will be merged with built-in Android project template. You can use the build-tool "--leave-temp --verbose" command-line options to see the built-in Android skeleton (for your project type), which may be useful to start customizing.