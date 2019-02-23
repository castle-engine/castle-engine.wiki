There are 2 basic methods to draw 2D stuff in *Castle Game Engine*:

* [Simple: Render using TGLImage](#simple-render-using-tglimage)
* [Full-featured: Render using TCastle2DScene](#full-featured-render-using-tcastle2dscene)

See also:

* [Why 2 methods to render stuff?](#why-2-methods-to-render-stuff)
* [Can these methods be combined, to render using TGLImage within TCastleScene?](#can-these-methods-be-combined-to-render-using-tglimage-within-tcastlescene)

# Simple: Render using TGLImage

Use `TGLImage` as your main way to draw. In this approach, you create `TGLImage` instance for each image, and then draw it in overridden `TUIControl.Render` method. This is the same approach as we use for our user-interface rendering (various `TUIControl` instances). **The main advantage of this approach is simplicity: you just draw 2D images.**

A similar approach is to draw your game using multiple `TCastleImageControl` instances. `TCastleImageControl` is a simple user-interface control that draws images, using `TGLImage` under the hood, exposing mostly the same features.

- Manual: 
    - http://castle-engine.io/manual_quick_2d_game.php contains some very basic demo of TGLImage usage.
    - http://castle-engine.io/manual_2d_user_interface.php talks about our user-interface.
    - http://castle-engine.io/manual_2d_ui_custom_drawn.php shows the "core" of this approach: new `TUIControl` descendant with your own `Render` implementation, in which we call `TGLImage.Draw`.

- The important API reference links:
    - In Castle Game Engine 6.4: [TGLImage](https://castle-engine.io/apidoc/html/CastleGLImages.TGLImage.html) and [TGLImageCore](https://castle-engine.io/apidoc/html/CastleGLImages.TGLImageCore.html). `TGLImageCore` is an ancestor of `TGLImage`.
    - In Castle Game Engine >= 6.5 they were merged into one class: [TDrawableImage](https://castle-engine.io/apidoc-unstable/html/CastleGLImages.TDrawableImage.html).
    - I use the name `TGLImage` throughout this document, to mean `TGLImage` or `TDrawableImage`, independent on CGE version, now.

- You can render sprites using the appropriate `TGLImage.Draw` overload (where you specify which part of the source image to render). Or use ready class `TSprite` (it uses `TGLImage` underneath).

- To render pixel-art, set `TGLImage.SmoothScaling` to `false`.

- Numerous engine demos use `TGLImage`. Example `isometric_game` draws simple map using it.

- Besides `TGLImage` and `TSprite`, there are also simple drawing helpers like `DrawRectangle`.

- To have fixed resolution (regardless of the actual window size in pixels), use UI scaling ( http://castle-engine.io/manual_2d_user_interface.php#section_scaling ). However, while it scales correctly all the existing `TUIControl` instances, you will need to put some additional work to make UI scaling affect your custom `TUIControl` descendant. This is documented at the bottom of http://castle-engine.io/manual_2d_ui_custom_drawn.php -- basically, look at your `ScreenRect` and scale all coordinates by `UIScale` before passing them to `TGLImage`. So the scaling is *not* hidden from you in this case -- you get the information you need, but you need to put some code to make it happen correctly.

    To have the scaling automatically applied, you can use `TCastleImageControl` instead of directly drawing with `TGLImage`. `TCastleImageControl` is an UI control that wraps `TGLImage` underneath, and allows to control the image like a normal UI control: with anchors, automatically applied scaling and so on.

- To use custom shader, set `TGLImage.CustomShader` or `TCastleImageControl.CustomShader`. Demo in `examples/images_videos/image_render_custom_shader.lpr`.

**Advice when to use**: This approach is very easy to start. You have relatively small API to learn. You just learn how to use `TGLImage`, and you draw inside your own `TMyControl.Render` however you like. **If all you really want is a flexible API to draw images -- this is it.**

# Full-featured: Render using TCastle2DScene

Use `TCastle2DSceneManager` (or `T2DSceneManager` in CGE <= 6.4). Add `TCastle2DSceneManager` control to the window, and inside it draw things by creating `TCastle2DScene` instances.

- Manual:
    - https://castle-engine.io/manual_load_3d.php introduces the `TCastleScene`, an ancestor of `TCastle2DScene`.
    - The `TCastleScene` is incredibly versatile. You can load game models from files. E.g. Spine animations, Blender models etc. You can play animations. Everything described on http://castle-engine.io/manual_scene.php works.
    - Using `T2DSceneManager` is briefly shown in http://castle-engine.io/manual_2d_user_interface.php .
    - https://castle-engine.io/manual_physics.php shows how to use physics with it.
    
- The engine examples `2d_dragon_spine_game` and `physics/physics_2d_game_sopwith/` show this approach.

- The important API reference links: [TCastleScene](https://castle-engine.io/apidoc/html/CastleScene.TCastleScene.html), [TCastleSceneCore](https://castle-engine.io/apidoc/html/CastleSceneCore.TCastleSceneCore.html), [TCastle2DSceneManager](https://castle-engine.io/apidoc-unstable/html/Castle2DSceneManager.TCastle2DSceneManager.html).

- To construct your own scene (not loaded from external file), you need to create a graph of X3D nodes. Various examples showing it are around the engine, the simpler is http://castle-engine.io/x3d_implementation_geometry2d.php . It instantiates a `TRectangle2DNode`. One could instead instantiate also `TIndexedFaceSetNode` which represents a free mesh, with custom texture coordinates and anything else you may need.

- You can render sprites by constructing your own `TIndexedFaceSetNode` instances and changing texture coordinates. Or you can use existing utility `tools/sprite-sheet-to-x3d/` that converts sprite sheets in various formats to an X3D model. Such model can then be easily loaded to `TCastle2DScene`, you can play it's animation (using `Scene.PlayAnimation` method, test with view3dscene menu "Animations -> Names Animations -> ..."). You can look at the X3D file using a text editor to see how the "sprite" is really just an `IndexedFaceSet` node with animated texture coordinates.

- To render pixel-art, set texture filtering to "nearest". It's easiest to do this by setting `Scene.Attributes.MagnificationFilter := magNearest`. Alternatively, you could control this on a particular shape using `TTexturePropertiesNode`, links on http://castle-engine.io/x3d_implementation_texturing.php .

- To have fixed resolution (regardless of the actual window size in pixels), set `TCastle2DSceneManager.ProjectionAuto` to `false` and set either `ProjectionHeight` or `ProjectionWidth`. See the `2d_dragon_spine_game` example. Or you can use UI scaling ( http://castle-engine.io/manual_2d_user_interface.php#section_scaling ) to just make `TCastle2DSceneManager` have the same width or height, regardless of the actual window size -- in this case, the projection width or height will be the same, even if you leave `TCastle2DSceneManager.ProjectionAuto` as `true`. All the scaling is completely hidden from you, inside `TCastle2DSceneManager` you just work in your preferred coordinates.

- You can use physics in this approach (see example `physics/physics_2d_game_sopwith/`).

- You can mix 2D and 3D freely. `TCastle2DSceneManager` is a descendant of a general `TCastleSceneManager`. The `TCastle2DSceneManager` defines projection settings and controls camera in a way that is usually most comfortable for 2D games, but it does not limit the rendering to 2D in any way. You can insert a `TCastleScene` with 3D content to `TCastle2DSceneManager`.

    (Or you could insert a `TCastle2DScene` into a 3D world in `TCastleSceneManager`. Really, every combination works. The "2D" classes can be mixed, and can even contain, 3D content. The "2D" classes add some comfortable stuff to make 2D rendering more natural (see API docs), but it's nothing limiting.)

- To use custom shader, use X3D shader nodes. Demo in `examples/3d_rendering_processing/display_box_custom_shaders.lpr`. You can use `ComposedShader` node and friends (that *override* standard engine shaders, see https://castle-engine.io/x3d_implementation_shaders.php ) or `Effect` node and friends (that *extend* standard engine shaders, see https://castle-engine.io/compositing_shaders.php ). Various demos as X3D scenes are inside [our demo models](https://github.com/castle-engine/demo-models), see in particular [shaders](https://github.com/castle-engine/demo-models/tree/master/shaders) and [compositing_shaders](https://github.com/castle-engine/demo-models/tree/master/compositing_shaders) subdirectories.

**Advice when to use**: 

* This approach is extremely versatile, so **this is the approach I advice if you plan to draw something more than images**. 

* This approach is also easy, if you mostly load 2D models from existing files (Spine JSON, X3D exported from Blender or sprite-sheet-to-x3d). But it is a little more work to construct your own X3D graph -- as there are simply a lot of X3D nodes that you can use. But it pays off in my experience, you really can do everything. Our [Cat-astrophe Games](http://cat-astrophe-games.com/) games ("Dragon Squash", "Escape from the Universe", ["The Unholy Society"](http://store.steampowered.com/app/746750/The_Unholy_Society/)) are all implemented using this approach.

* This approach allows engine to take care of animations, physics, and other cool stuff for you.

# Why 2 methods to render stuff?

Because they are both useful :) 

* Drawing using TGLImage is imperative. 
* Settings things up using TCastle2DScene is declarative.

The *declarative* approach is more powerful (the engine can do automatically a lot of more stuff for you, this way).

The *imperative* stuff is simpler to use, and enough for simple use-cases. I wondered about removing this approach, but it seems many people like it, and it *is* enough for many use-cases.

# Can these methods be combined, to render using TGLImage within TCastleScene?

I plan to enable rendering using TGLImage into a TCastleScene one day. Then you could render user interface into TCastleScene, rotate this TCastleScene, and have easy user-interface in 3D. This is part of https://castle-engine.io/planned_features.php .
