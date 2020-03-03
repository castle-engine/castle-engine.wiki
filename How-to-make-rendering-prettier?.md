This page is the opposite of the manual page [How to optimize your games](https://castle-engine.io/manual_optimization.php) :)

* Use bump mapping (by `Material.normalTexture` or `PhysicalMaterial.normalTexture`. Deprecated: by `CommonSurfaceShader.normalMap` or `Appearance.normalMap`). In general, use `Material` with various optional texture slots it offers: diffuse texture, specular texture, emissive texture, normal map etc. 

    Deprecated: See [ComonSurfaceShader](http://castle-engine.io/x3d_implementation_texturing_extensions.php#section_ext_common_surface_shader) documentation. Our [Blender exporter](http://castle-engine.io/creating_data_blender.php) can export X3D or castle-anim-frames files with the `CommonSurfaceShader` node set up.

* Use engine effects like [shadows](https://castle-engine.io/x3d_extensions_shadow_maps.php) and [screen effects](https://castle-engine.io/x3d_extensions_screen_effects.php).

* Set shading to Phong. You can [set shading per-shape](http://castle-engine.io/x3d_implementation_shape_extensions.php#section_ext_shading), but usually it's easier to just set `Scene.Attribtues.PhongShading := true` for the whole scene (TCastleScene instance).

    Note that Phong shading is activated automatically (for a particular shape) when you use bump mapping or shadow maps or some other engine effect. So you may not need to actually request it explicitly.

* Use post-processing, called "screen effects" in our engine: https://castle-engine.io/x3d_extensions_screen_effects.php

* Coming soon: You will be able to use [physically based rendering (PBR), see my plans](https://github.com/michaliskambi/x3d-tests/wiki/Include-PhysicalMaterial-and-PhysicalEnvironmentLight-in-the-official-X3D-specification).