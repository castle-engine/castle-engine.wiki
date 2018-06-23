Here we list the features not (yet!) implemented in [Castle Game Engine](https://castle-engine.sourceforge.io/) for OpenGLES (which is used by default on Android and iOS, although can be tested on other platforms too), but already implemented for OpenGL (used by default on desktops).

Note that, except issues listed below, **everything else that works on desktops (Linux, Windows, MacOSX) should also work flawlessly on OpenGLES (Android, iOS)**! See [the engine features](https://castle-engine.sourceforge.io/features.php) :)

**Contributions to fix/implement missing features below are very welcome!** We tried to give below a detailed overview of what is needed for a particular feature, to make it easier to jump in and help :)

OpenGLES renderer
====

1. (*Easy*) **Shadow volumes**. Initializing stencil buffer is not a problem on OpenGLES. We need to 
    1. fix [castleshapeinternalrendershadowvolumes.pas](https://github.com/castle-engine/castle-engine/blob/master/src/x3d/opengl/castleshapeinternalrendershadowvolumes.pas) to use VBOs and shaders (right now it uses old fixed-function for rendering). It should be changed to use VBOs and `simplest.vs` / `simplest.fs` shaders, I advice looking at [castlesceneinternalocclusion.pas](https://github.com/castle-engine/castle-engine/blob/master/src/x3d/opengl/castlesceneinternalocclusion.pas) that does this correctly now.
    2. later, you may also fix TGLRenderToTexture to honour PackedStencilDepth for OpenGLES (to be able to use FBO with stencil, for screen effects and cubemap mirrors).

1. (*Easy*) **Shadow maps**. OpenGLES does not have `sampler2DShadow` type, `shadow2D`/`shadow2DProj` functions in GLSL, and `ARB_shadow` extension. However, we can just use normal 2D depth textures for shadow maps, this works and `GL_OES_depth_texture` seems universally supported. We can already generate a depth/shadow texture using FBO on OpenGLES (test e.g. [rendered_texture.x3dv demo](https://github.com/castle-engine/demo-models/blob/master/rendered_texture/rendered_texture.x3dv), showing that `RenderedTexture` with depth=TRUE works fine on OpenGLES). 
    So, fixing shadow maps on OpenGLES is a matter of 
    1. fixing [shadow_map_common.fs](https://github.com/castle-engine/castle-engine/blob/master/src/x3d/opengl/glsl/shadow_map_common.fs) to implement shadow maps in GLSL by normal texture sampling. See e.g. https://www.codeproject.com/Articles/822380/Shadow-Mapping-with-Android-OpenGL-ES . 
    2. testing!

1. (*Very easy*) **3D textures**. They are part of OpenGLES 3.0 standard, but are also available on some OpenGLES 2.0 devices through extension. The existing OpenGL code for them should work, just some constants need to be adjusted and tested. A demos of 3D textures can be found in [demo-models/texturing_advanced](https://github.com/castle-engine/demo-models/tree/master/texturing_advanced).

1. (*Very easy*) **Occlusion query**. The implementation in [castlesceneinternalocclusion.pas](https://github.com/castle-engine/castle-engine/blob/master/src/x3d/opengl/castlesceneinternalocclusion.pas) is mostly valid for OpenGLES already: it uses VBOs and shaders for rendering. However, it needs fixing to use triangles instead of quads (OpenGLES does not support GL_QUAD primitive). Also, we should use [EXT_occlusion_query_boolean](https://www.khronos.org/registry/OpenGL/extensions/EXT/EXT_occlusion_query_boolean.txt) that has a chance to exist on OpenGLES.

1. (*Medium*) **Wireframe rendering**. Since `glPolygonMode` is not available at all on OpenGLES, we need to be able to generate wireframe geometry arrays on CPU, adding a "wireframe" option to `CastleArraysGenerator` that will generate a different (line) primitive for TGeometryArrays. Then the renderer can use such TGeometryArrays for OpenGLES.

    This is started now, by having <code>Shape.shading = "WIREFRAME"</code> option, see (Shape.shading field)[https://castle-engine.sourceforge.io/x3d_implementation_shape_extensions.php#section_ext_shading] . We need to 
    * make it available for *all* geometry shapes
    * make this feature more flexible, so that the renderer can switch between wireframe/non-wireframe rendering without any cost.
    * And then we can implement Attribute.WireframeEffect on OpenGLES correctly,
    * and allow to set Wireframe on specific viewports (so that some viewports may view wireframe, independent of others) on OpenGLES.

1. (*Medium*) **Custom clip planes**. One solution is to discard pixels in the fragment shader. Search [castlerendererinternalshader.pas](https://github.com/castle-engine/castle-engine/blob/master/src/x3d/opengl/castlerendererinternalshader.pas) for `TShader.EnableClipPlane`.

    It's not an optimal solution: you will effectively render the whole, unclipped 3D object, and only clip it in the screen space in fragment shader. As far as I know, fixed-function `glClipPlane` is doing something much better, it actually clips the geometry. But I don't know can we do something more optimal on OpenGLES, to have a variable number (8 or less) custom clip planes.

    A non-trivial testcase to check is in [demo-models: clip_plane.x3dv](https://github.com/castle-engine/demo-models/blob/master/x3d/clip_plane.x3dv).

Other missing features on Android / iOS
====

* (*Easy*) The **FreeType library is not yet packaged automatically** with the iOS application, so loading font files from .ttf files will fail on iOS. This should be trivial to fix: just add the `freetype` as a service for iOS, to `castle-engine/tools/build-tool/data/ios/services/` . FreeType is available as CocoaPod: https://cocoapods.org/?q=freetype and this should allow adding it to the project really easy. See https://github.com/castle-engine/castle-engine/wiki/iOS-Services about iOS services.

    Note: on Android, this issue is already closed in Castle Game Engine 6.5 (on GitHub) by https://github.com/castle-engine/castle-engine/pull/94 . So if you need FreeType on Android, just get the latest engine version from https://github.com/castle-engine/castle-engine .

    Another alternative is to try using Pascal reimplementation of FreeType: see Lazarus sources lazarus/components/lazutils/lazfreetype.pas, and http://wiki.freepascal.org/LazFreeType . It's a pure Pascal implementation, as far as I know. You don't need to deal with compiling FreeType C code for Android then, but you will need to test it and possibly adjust CGE code that uses freetype to work with LazFreeType. You can copy LazFreeType to CastleNativeFreeType or such -- we cannot use LCL (because CGE core does not depend on LCL), but we can just copy the code (licenses are compatible).

* On-screen keyboard on iOS is not available yet. On Android it's partially working since CGE 6.5 (we can show the keyboard, but we don't process keys yet).

* FindFiles on Android doesn't descend into subdirectories. Fixing it requires generating special file with full package contents inside CGE package.

* TGLImage.GetContents is not available on OpenGLES, as it doesn't support glGetTexImage. Fixing it is a matter of implementing alternative way that draws texture to FBO and grabs using SaveScreenGL (using glReadPixels internally).