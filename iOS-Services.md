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

## apple_game_center

Integration with the [Apple Game Center](https://developer.apple.com/game-center/).

You will need to configure the achievements, leaderboars in the Game Center section of _iTunes Connect_. [See the Apple documentation for the details](https://developer.apple.com/library/content/documentation/LanguagesUtilities/Conceptual/iTunesConnectGameCenter_Guide/Introduction/Introduction.html#//apple_ref/doc/uid/TP40013726).

From your game, you can use `TGameService` class from the `CastleGameService` unit to send achievements and more using the _Apple Game Center_. See the `examples/2d_dragon_spine_game/` example, in particular the [Game.pas unit source code](https://github.com/castle-engine/castle-engine/blob/master/examples/2d_dragon_spine_game/code/game.pas).
    
## ogg_vorbis

This integrates your project with Tremolo to allow loading and playing OggVorbis music on iOS.

*This service is automatically added to your project if it has a dependency on OggVorbis, which in turn is automatic if your game data includes some `.ogg` file.* So there's seldom a need to request this service explicitly.

