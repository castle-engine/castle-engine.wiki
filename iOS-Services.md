Table of Contents
=================

* [How to use iOS services in Castle Game Engine projects](#how-to-use-ios-services-in-castle-game-engine-projects)
* [Currently supported services:](#currently-supported-services)
  * [apple\_game\_center](#apple_game_center)
  * [game\_analytics](#game_analytics)
  * [google\_analytics](#google_analytics)
  * [icloud\_for\_save\_games](#icloud_for_save_games)
  * [in\_app\_purchases](#in_app_purchases)
  * [ogg\_vorbis](#ogg_vorbis)
* [Common notes for services using CocoaPods](#common-notes-for-services-using-cocoapods)

# How to use iOS services in Castle Game Engine projects

Inside the [[CastleEngineManifest.xml|CastleEngineManifest.xml examples]] you can declare which additional services you want to integrate with your iOS application. It looks like this:

~~~~xml
<?xml version="1.0" encoding="utf-8"?>
<project name="castle_spine" game_units="Game">
  <ios>
    <services>
      <service name="apple_game_center" />
    </services>
  </ios>
</project>
~~~~

# Currently supported services:

  * [apple\_game\_center](#apple_game_center)
  * [game\_analytics](#game_analytics)
  * [google\_analytics](#google_analytics)
  * [icloud\_for\_save\_games](#icloud_for_save_games)
  * [in\_app\_purchases](#in_app_purchases)
  * [ogg\_vorbis](#ogg_vorbis)

## apple_game_center

Integration with the [Apple Game Center](https://developer.apple.com/game-center/).

To use this, you will need to configure your application integration with _Game Center_ on the Apple websites:

* Login to https://developer.apple.com/ and create your App ID (if not created already) using the `qualified_name` like `io.castleengine.castlespine`.
* Add _Game Center_ feature to your App ID (see the screenshot below):

    <a href="https://castle-engine.sourceforge.io/images/original_size/app_id_gamekit.png"><img src="https://castle-engine.sourceforge.io/images/thumb_size/app_id_gamekit.png" alt="Add GameKit to App Id"></a>
* Login to https://itunesconnect.apple.com/ and configure the achievements, leaderboars in the _Game Center_ section of _iTunes Connect_. [See the Apple documentation for the details](https://developer.apple.com/library/content/documentation/LanguagesUtilities/Conceptual/iTunesConnectGameCenter_Guide/Introduction/Introduction.html#//apple_ref/doc/uid/TP40013726).

Then from your Pascal code, you can use `TGameService` class from the `CastleGameService` unit to send achievements and more using the _Apple Game Center_. See the `examples/2d_dragon_spine_game/` example, in particular the [Game.pas unit source code](https://github.com/castle-engine/castle-engine/blob/master/examples/2d_dragon_spine_game/code/game.pas).

**Savegames in the cloud** work too. Use simple methods `TGameService.SaveGameSave`, `TGameService.SaveGameLoad` from Pascal code. Notes:

* User must be logged into the iCloud, and have _iCloud Drive_ enabled, [see Apple documentation](https://developer.apple.com/library/content/documentation/NetworkingInternet/Conceptual/GameKit_Guide/SavedGames/SavedGames.html).

* You must enable iCloud for your App ID in your https://developer.apple.com/ account.

* You need to use an additional service `icloud_for_save_games`. In effect, in the application settings in XCode, you should see that the _iCloud_ is active, with _iCloud Documents_ selected. Like on the screenshot below. (_You should not need to adjust them, the generated XCode project should be already correct. The screenshot is only to allow you to make sure._)

    <a href="https://castle-engine.sourceforge.io/images/original_size/xcode_icloud_settings.png"><img src="https://castle-engine.sourceforge.io/images/thumb_size/xcode_icloud_settings.png" alt="XCode iCloud Settings for Apple Game Center with savegames"></a>

## game_analytics

Integration with the [Game Analytics](https://gameanalytics.com/). 

From you game Pascal code, use [TAnalytics class in the CastleAnalytics unit](https://castle-engine.sourceforge.io/apidoc/html/CastleAnalytics.TAnalytics.html). Initialize them with [InitializeGameAnalytics method](https://castle-engine.sourceforge.io/apidoc/html/CastleAnalytics.TAnalytics.html#InitializeGameAnalytics) and send events to the analytics service using various methods like [Event](https://castle-engine.sourceforge.io/apidoc/html/CastleAnalytics.TAnalytics.html#Event). **Also, all the purchases done using `in_app_purchases` service are automatically send to analytics, with correct price and currency.**

Note that you _can_ have both _Game Analytics_ and _Google Analytics_ initialized at the same time. We will send all events to both of them.

[This service uses CocoaPods, so make sure you have CocoaPods installed.](#common-notes-for-services-using-cocoapods)

## google_analytics

Integration with the [Google Analytics](https://analytics.google.com/). 

From you game Pascal code, use [TAnalytics class in the CastleAnalytics unit](https://castle-engine.sourceforge.io/apidoc/html/CastleAnalytics.TAnalytics.html). Initialize them with [InitializeGoogleAnalytics method](https://castle-engine.sourceforge.io/apidoc/html/CastleAnalytics.TAnalytics.html#InitializeGoogleAnalytics) and send events to the analytics service using various methods like [Event](https://castle-engine.sourceforge.io/apidoc/html/CastleAnalytics.TAnalytics.html#Event). **Also, all the purchases done using `in_app_purchases` service are automatically send to analytics, with correct price and currency.**

Note that you _can_ have both _Game Analytics_ and _Google Analytics_ initialized at the same time. We will send all events to both of them.

[This service uses CocoaPods, so make sure you have CocoaPods installed.](#common-notes-for-services-using-cocoapods)

Note: You need to create a new "property" in _Google Analytics_ for tracking your mobile application, and obtain a "tracking ID" (like `UA-xxx`). However, since Google now advices using Firebase for tracking mobile applications, if you click on "Mobile" when creating a new Google Analytics property, it will suggest you to connect your application to Firebase. Instead, _create a "Website" property in "Google Analytics" to get a normal tracking ID, and then change the "view" to see mobile application data_. See:

* https://stackoverflow.com/questions/44142353/creating-google-analytics-property-not-using-firebase
* https://stackoverflow.com/questions/45853012/add-google-analytics-to-android-app-without-firebase
* https://stackoverflow.com/questions/44421865/is-firebase-now-mandatory-for-use-of-google-analytics-mobile-properties

## icloud_for_save_games

This service enhances the `apple_game_center` service to be able to store savegames in the cloud. See the `apple_game_center` documentation above.

## in_app_purchases

Allows to sell products within the iOS application, through the _Apple AppStore_.

In your game, use the [TInAppPurchases class from the CastleInAppPurchases unit](https://castle-engine.sourceforge.io/apidoc/html/CastleInAppPurchases.TInAppPurchases.html) to communicate with the AppStore, requesting information about the products, purchasing etc.

You need (paid) Apple developer account to use this. And you will need to sign some legal forms to enable in-app purchases. See the [Apple documentation](https://developer.apple.com/in-app-purchase/) for all the details. And you will need to configure the products that can be purchased on the [Apple iTunes Connect website](https://itunesconnect.apple.com/). 

Be sure to check that the capability _"In-App Purchase"_ is also _Enabled_ for given _App ID_, in your _Apple Developer Account_.

## ogg_vorbis

This integrates your project with Tremolo to allow loading and playing OggVorbis music on iOS.

*This service is automatically added to your project if it has a dependency on OggVorbis, which in turn is automatic if your game data includes some `.ogg` file.* So there's seldom a need to request this service explicitly.

# Common notes for services using CocoaPods

Some of the services use [CocoaPods](https://cocoapods.org/) for installing 3rd-party dependencies easily (e.g. _Game Analytics_ or _Google Analytics_ libraries).

In order to use such sevices:

1. You need to have [CocoaPods](https://cocoapods.org/) installed on your system. Just execute `sudo gem install cocoapods` in the terminal, it should make the `pod` command available on your `$PATH`.

    The build tool will internally use `pod` to download and install service dependencies. This happens completely automatically. If you never used CocoaPods before, be aware that the 1st run may take a while (even a couple of minutes) as a large CocoaPods repository is downloaded.

2. You should no longer open the project using `my_project_name.xcodeproj` file. This will not work, as the `libPods...` library will not be built in this case. Instead, open and run in XCode the `my_project_name.xcworkspace` file (it is in the same directory as `my_project_name.xcodeproj`). Using this will correctly build and run the project with dependencies.