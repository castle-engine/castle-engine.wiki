For your information, here are some features that did not make it into the Castle Game Engine for OpenGLES/Android/iOS. Besides things listed below, **everything else that works on desktops (Linux, Windows, MacOSX) should also work flawlessly on OpenGLES (Android, iOS)**! See e.g. http://castle-engine.sourceforge.net/features.php for a list of engine features :)

**Contributions to fix/implement missing features below are of course very welcome!** We tried to give below a detailed overview of what is needed for a particular feature, to make it easier to jump in and help :)

OpenGLES renderer
====

1. (*Easier*) **Shadow maps**. OpenGLES does not have sampler2DShadow and shadow2D/shadow2DProj in GLSL and ARB_shadow. However, we can just use normal 2D depth textures for shadow maps, this works and GL_OES_depth_texture seems universally supported. We can already generate a depth/shadow texture using FBO (see e.g. demo_models/rendered_texture/rendered_texture.x3dv , showing that RenderedTexture with depth=TRUE works fine on OpenGLES). So fixing this is a matter of 1. fixing src/x3d/opengl/glsl/shadow_map_common.fs to realize shadow maps by normal texture sampling. See e.g. http://blog.shayanjaved.com/2011/05/20/android-opengl-es-2-0-shadow-mapping/ . 2. testing.

* (*Easier*) **Shadow volumes**. Initializing stencil buffer is not a problem on OpenGLES. We need to 1. fix TCastleScene.RenderSilhouetteShadowVolume to use VBOs (right now `src/x3d/opengl/castleshapeinternalrendershadowvolumes.pas` uses fixed-function for rendering) and eventually 2. fix TGLRenderToTexture to honur PackedStencilDepth for OpenGLES (to be able to use FBO with stencil, for screen effects and cubemap mirrors).

* (*Medium*) **Wireframe rendering**. Since glPolygonMode is not available at all on OpenGLES, we need to be able to generate wireframe geometry arrays on CPU, adding a "wireframe" option to CastleArraysGenerator that will generate a different (line) primitive for TGeometryArrays. Then the renderer can use such TGeometryArrays for OpenGLES.

  This is started now, by having <code>Shape.shading = "WIREFRAME"</code> option, see http://michalis.ii.uni.wroc.pl/cge-www-preview/x3d_extensions.php#section_ext_shading . We need to 
  * make it available for *all* geometry shapes
  * make this feature more flexible, so that the renderer can switch between wireframe/non-wireframe rendering without any cost.
  * And then we can implement Attribute.WireframeEffect on OpenGLES correctly,
  * and allow to set Wireframe on specific viewports (so that some viewports may view wireframe, independent of others) on OpenGLES.

* (*Harder?*) **Custom clip planes**. Not sure is this possible at all on OpenGLES, without discarding pixels in fragment shader --- which would be bad for performance (you would effectively render the whole, unclipped 3D object, and only clip it in the screen space in fragment shader). Search `src/x3d/opengl/castlerendererinternalshader.pas` for "clipplane" stuff.

* (*Very easy*) **3D textures**. They are only part of OpenGLES 3.0 standard, but are also available on some OpenGLES 2.0 devices through extension. The existing OpenGL code for them should work, just some constants need to be adjusted and tested.

* (*Very easy*) **Occlusion query**. The implementation in `src/x3d/opengl/castlesceneinternalocclusion.pas` is mostly valid for OpenGLES already -- it uses VBOs and shaders for rendering. However, it needs fixing to use triangles instead of quads (OpenGLES does not support GL_QUAD primitive). Also, we should use https://www.khronos.org/registry/OpenGL/extensions/EXT/EXT_occlusion_query_boolean.txt that may exist on OpenGLES.

Others
====

* (*Easier*) The **FreeType library is not yet packaged automatically** with the Android or iOS application, so loading font files from .ttf files will fail on Android and iOS. This should be trivial to fix, for Android: just find the freetype library (.so) and place it in the `castle-engine/tools/build-tool/data/android/integrated-services/` as a service like `freetype` (analogous to `sound` and `ogg_vorbis` services, see [[components list|Android-Project-Services-Integrated-with-Castle-Game-Engine]]). And make it automatically added by the build tool as necessary (again, look at what `sound` and `ogg_vorbis` services do). Similar for iOS (see how `ogg_vorbis` service is done for iOS).