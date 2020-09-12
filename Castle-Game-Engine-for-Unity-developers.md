If you come with a knowledge of another game engine, like _Unity_, this page will try to explain how some concepts map to _Castle Game Engine_. If you have any questions, remember to ask on [forum](https://forum.castle-engine.io/), [Discord chat or other places](https://castle-engine.io/talk.php).

Table of Contents:

* [What is the equivalent of Unity GameObject?](#what-is-the-equivalent-of-unity-gameobject)
* [How to design a level composed from multiple assets, creatures etc.?](#how-to-design-a-level-composed-from-multiple-assets-creatures-etc)
* [Where to place code for specific actors (like creatures, items)? What is the equivalent of "adding a MonoBehaviour to a GameObject"?](#where-to-place-code-for-specific-actors-like-creatures-items-what-is-the-equivalent-of-adding-a-monobehaviour-to-a-gameobject)
* [Why does editor template "3D FPS Game" show a different approach than examples/fps_game?](#why-does-editor-template-3d-fps-game-show-a-different-approach-than-examplesfps_game)
* [Should I use TCastleWindowBase or TCastleControlBase?](#should-i-use-tcastlewindowbase-or-tcastlecontrolbase)
* [Where is Time.timeScale?](#where-is-timetimescale)
* [Where is Time.deltaTime?](#where-is-timedeltatime)
* [Unity Services](#unity-services)
* [Shaders](#shaders)

## What is the equivalent of Unity `GameObject`?

For game objects (not user-interface), the closest equivalent of `GameObject` is the `TCastleTransform` class. Instances of `TCastleTransform` can be arranged in a hierarchy, where each element transforms (moves, rotates, scales) the children. At the bottom of such hierarchy you will usually use `TCastleScene` instances, which are descendants of `TCastleTransform` that can actually render/animate/collide a model. Simply set `TCastleScene.Url` to load your model there.

Our manual documents `TCastleScene` and `TCastleTransform` features: https://castle-engine.io/manual_load_3d.php , https://castle-engine.io/manual_scene.php .

The `TCastleTransform` hierarchy is placed in a `TCastleViewport`, which is a 2D user-interface element (descendant of `TCastleUserInterface`).

All the user-interface is comprised of descendants of `TCastleUserInterface`. It has many ancestors, like

- obvious user interface controls `TCastleButton`, `TCastleLabel`, `TCastleRectangleControl`, `TCastleImageControl`...

- layouts `TCastleVerticalGroup`, `TCastleHorizontalGroup`,

- and finally a critical UI component `TCastleViewport` which is a "gateway" to actually render a hierarchy of `TCastleTransform`.

See https://castle-engine.io/manual_2d_user_interface.php about 2D user interface.

## How to design a level composed from multiple assets, creatures etc.?

In the simplest case, for each 3D model, you create a `TCastleScene` instance. You can do this visually, using the [CGE editor](https://castle-engine.io/manual_editor.php), or from code.

Follow the template "3D FPS Game" (create it by running our editor, choose _"New Project"_ and then choose _"3D FPS Game"_ as a starting point). In the resulting project, open the design `data/state_play.castle-user-interface` in the editor, to actually see what I mean (in this and previous answer).

TODO: I'm working right now on comfortable gizmos to move/rotate/scale TCastleTransform in the editor. Yes, it is a critical feature to make the editor fully-functional -- which is why this feature blocks the CGE 7.0 release now :)

## Where to place code for specific actors (like creatures, items)? What is the equivalent of "adding a MonoBehaviour to a GameObject"?

There are multiple ways how you can control CGE stuff:

1. You can create class descendants from existing classes (including, but not limited to, `TCastleTransform` and `TCastleUserInterface` descendants), and override virtual methods there. E.g. you can override `TCastleTransform.Update` to update something every frame.

    This is a typical OOP approach. This is like _Unreal Engine_ allowing you to define your own actors classes that override base classes.

    You can even register your custom classes to be available in the editor, see https://github.com/castle-engine/castle-engine/blob/master/tools/castle-editor/README.md#include-custom-project-specific-components-in-the-visual-designer .

2. You can assing events, like `OnPress`. Most UI controls expose obvious events, like `TCastleButton.OnClick`. You are free to handle these events at one central place (like an LCL `TForm` descendant, or CGE `TUIState` descendant) or decentralized (e.g. create a different instance of your own class like `TCreatureHandler` to handle each different creature, different item).

    This is just like UI in Lazarus LCL or Delphi VCL.

3. You can use composition to add components that handle parent behaviour. You can simply create your own descendant of `TCastleTransform` like `TEnemy` where you override `Update`, and "attach" this instance to a parent that contains your creature (e.g. parent may be `TCastleScene`). The `TEnemy` this way can process `Update` and can determine the parent transformation. The `TEnemy` can access the parent directly using `TCastleTransform.UniqueParent`, or the parent to "drive" may be specified explicitly through your own property.

    This approach can be similar to Unity MonoBehaviour composition. Effectively, you have a reusable component that does something on a parent.

    Our template "3D FPS Game" (create it by running our editor, choose _"New Project"_ and then choose _"3D FPS Game"_ as a starting point) shows exactly this approach. It defines a trivial class that defines the logic of an enemy. The `TEnemy` is a `TCastleTransform` instance, and it adds itself as `TCastleScene` child, thus it receives events like `Update`. It an analogy of a Unit MonoBehaviour being added as a component to GameObject, and thus you can use the MonoBehaviour's `Update` method.

    You can attach `TEnemy` to a parent by code (see again template "3D FPS Game" for the most trivial approach to this, it just enumerates enemies by finding them by name in the loaded design). Alternatively, you could add `TEnemy` in editor, if you register it using the editor (see https://github.com/castle-engine/castle-engine/blob/master/tools/castle-editor/README.md#include-custom-project-specific-components-in-the-visual-designer ).

## Why does editor template "3D FPS Game" show a different approach than `examples/fps_game`?

The `fps_game` example shows how to use our [Utilities for typical 3D games](https://castle-engine.io/manual_3d_utlities_overview.php) that are included in `CastleCreatures`, `CastleItems` and friend units. It is an older example, not using CGE editor.

On one hand, the `examples/fps_game` approach gives you more things "out of the box" now. E.g. using this approach, you can trivially get a creature that knows how to travel in 3D space, how to approach an enemy to have a good position to shoot a missile or do a close-range attack. On the other hand, `examples/fps_game` approach doesn't map nicely to CGE editor, and is not absolulety flexible (although it may be quite enough for a typical first-person shooter, and there are many ways to customize it -- see subpages of https://castle-engine.io/manual_high_level_3d_classes.php , and see TMedKitResource and TMedKit classes in `fps_game`).

So `examples/fps_game` and our template "3D FPS Game" present a *different* approach to creating an FPS game. We know about it, and it as a TODO, of course we want to remove this discrepancy. The plan to do this is mentioned at the bottom of https://castle-engine.io/manual_3d_utlities_overview.php and https://castle-engine.io/planned_features.php . Basically our API from CastleCreatures will be adjusted to easily create a "ready" TEnemy with more intelligence out of the box. IOW, we will make the approach from template "3D FPS Game" more powerful, it will be trivial to create your own `TEnemy` that has advanced intelligence.

What to do right now:

- If you want to have flexibility, I would advice following "3D FPS Game" template idea, and create your own creature AI.

- Only if you want to have something close to what `examples/fps_game` presents, i.e. a typical first-person shooter, then follow `examples/fps_game` approach.

## Should I use TCastleWindowBase or TCastleControlBase?

A short summary of the answer: Use TCastleWindowBase. If all you want is a cross-platform game, where everything is rendered using Castle Game Engine. If you come here and want to "just make a game using CGE", use `TCastleWindowBase`.

Details: The difference is outlined on https://castle-engine.io/manual_window.php :

- TCastleControlBase means that engine rendering is inside Lazarus form. That is, TCastleControlBase is a regular Lazarus control that can be placed on a larger form. You can use Lazarus designer to place LCL controls, and you can use CGE editor to design CGE controls (within TCastleControlBase).

- TCastleWindowBase means that engine rendering is a separate window, and we're not using LCL. You can use CGE editor to design controls. So you lose access to LCL controls, but in exchange you get perfect cross-platform code (Android, iOS, Switch only with with TCastleWindowBase).

In both cases, you can use Lazarus as an IDE -- to write code, debug etc. In both cases, you can use CGE editor to design CGE controls (that go inside TCastleControlBase or TCastleWindowBase).

## Where is `Time.timeScale`?

An equivalent of it (but only for the particular scene) is in CGE `TCastleScene.TimePlayingSpeed`.

## Where is `Time.deltaTime`?

In `Container.Fps.SecondsPassed`. See the https://castle-engine.sourceforge.io/manual_quick_2d_game.php for the most trivial usage example.

In you override the `TCastleTransform.Update` method, then you also have an explicit argument `SecondsPassed` that contains this value.

## Unity Services

Mobile services like ads, analytics, in-app purchases and more are available as [Android services](https://github.com/castle-engine/castle-engine/wiki/Android-Services) or [iOS services](https://github.com/castle-engine/castle-engine/wiki/iOS-Services). You declare them in [CastleEngineManifest.xml](https://github.com/castle-engine/castle-engine/wiki/CastleEngineManifest.xml-examples) and then build the project using our [build tool](https://github.com/castle-engine/castle-engine/wiki/Build-Tool). These allow to integrate your code with various 3rd-party services (from Google, Apple and others) or use mobile APIs that require special permissions (like vibrations).

The concepts of such "services" is cross-platform (not limited to Android or iOS of course). Other platforms may get such "services" at some point too.

However, for now, integration of CGE with 3rd-party services on desktops was possible to be done by "regular" Pascal units, without the need to introduce a "service" concept on a technical level.

## Shaders

If you're interested in shaders, you can of course replace or enhance the shaders used by our engine. 

We have [compositing shaders](https://castle-engine.io/compositing_shaders.php) which is like Unity3d "surface shaders" but on steroids :)  I'm a bit proud of this, it really allows to easily write a piece of shader code and add it to some shapes, and (compared to Unity3d "surface shaders") it has some cool new features, like the ability to combine many effects (so you can write one shader effect, maybe add another shader effect), or changing shading of lights or textures or making proceduraly generated (on GPU) textures.
