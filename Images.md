There are a few ways to display an image using _Castle Game Engine_.

1. When the image is part of a 2D user-interface, use [TCastleImageControl](https://castle-engine.io/apidoc-unstable/html/CastleControls.TCastleImageControl.html). Set the `TCastleImageControl.URL` to load the image.

2. You can load the image to `TCastleScene`, using the `TCastleScene.Load` method (or by setting `TCastleScene.URL`). While traditionally `TCastleScene` is used for "heavier" 3D and 2D assets, it is perfectly suitable to also just use it to render a trivial rectangle with a simple image. See CGE manual about loading and using scenes: [loading, displaying a scene](https://castle-engine.io/manual_load_3d.php), [transform, animate etc. a scene](https://castle-engine.io/manual_scene.php). 

    Under the hood, this method creates nodes to define a rectangle, and applies the image as a texture. The "manual" way of achieving the same is [presented in the example code here](https://castle-engine.io/x3d_implementation_geometry3d.php#section_example_pascal_rect).

3. The last method is to load the image to `TDrawableImage`. This is the low-level approach, where you will need to manually handle drawing the image at the appropriate moment, following [manual about custom-drawing UI things in CGE](https://castle-engine.io/manual_2d_ui_custom_drawn.php).

The approaches 1 and 2 can be used when designing the game in the [editor](https://castle-engine.io/manual_editor.php) and are more advised. 

All approaches handle all the image formats supported by CGE, like PNG or JPG; see [castle-view-image](https://castle-engine.io/castle-view-image.php) docs for the full list.

# Parameters when loading image to TCastleScene

By default we display an entire image. Alternatively, when loading the image to `TCastleScene`, you can use a special syntax with URL anchors to specify a subset of the image. That is, instead of

```
my_image.png
```

you can load

```
my_image.png#left:100,bottom:100,width:256,height:256
```

This will cut the appropriate subset of the image. 

These are the parameters:

* `left` 	

    Left coordinate of chosen rectangle (in image pixels)

* `bottom` 	

    Bottom coordinate of chosen rectangle (in image pixels)

* `width` 	

    Width of chosen rectangle (in image pixels)

* `height` 	

    Height of chosen rectangle (in image pixels)

All the parameters are integers (we have not yet found a use-case to make them floats, but please tell us if you have such use-case).

Note that if you specify area that is too large (outside of the actual image area), the excessive pixels will show the clamped image border (the image is simply rendered as a texture with repeat=FALSE).
