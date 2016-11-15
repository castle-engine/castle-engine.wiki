# Exporting from Blender to X3D

A collection of hints about using the Blender X3D exporter. They apply to the standard X3D exporter distributed with [Blender](http://blender.org/) and to our modified exporter version available from http://castle-engine.sourceforge.net/blender.php .

* It **does not support animations**. To export animations from Blender that can work in [Castle Game Engine](http://castle-engine.sourceforge.net/) and [view3dscene](http://castle-engine.sourceforge.net/view3dscene.php), use our [Blender KAnim exporter](http://castle-engine.sourceforge.net/blender.php) instead. The KAnim exporter internally exports to a series of X3D files, so the rest of this page still matters to you anyway:)

* To successfully **export the UV textures**, you should either select the *"Face Textures"* option at the material, or add the appropriate texture (with *Image or Movie* type, and with correct *UV* chosen) to the material. The second option is a little more work (you will need to create multiple materials if you use multiple textures on the same mesh), but it's also better (different material settings for each texture allow additional tweaking, e.g. multiplying it with color). 

* The latest versions **support  multiple materials (and so, also textures) on the same mesh**.

<!--  Internally, they will be split into multiple X3D Shapes (since X3D does not allow to use multiple materials on the same mesh, for speed). But this is completely invisible for you. -->

* **Assign some material to your meshes, or they will be unlit**. In Blender render, the lack of material means that an object has a default grayish material. But in X3D, the lack of material means that an object is *unlit* (not affected by the usual light calculation; "shadeless" in Blender terms). To work around this, just create a new material on your object, never leave it without any materials.

  To easily assign a material to all the selected objects, use in Blender <i>Ctrl + L</i> and choose <i>Materials</i>.

  When creating a material, consider also changing the diffuse color to white, as the default is grayish (0.8,0.8,0.8). Consider also darkening the specular color, as the default Blender specular is very bright, which results in a plastic/polished/artificial look, which is often *not* what you want.

* Make sure to **select <tt>Path Mode</tt> as <tt>Relative</tt>**. Otherwise, the default texture URL will be an absolute filename to the texture on your system, which will not work on other people's computers.

* Latest exporter **honours the <tt>Backface culling</tt> setting in Blender**. It makes the back faces invisible. If it's not OK, try flipping the normals (*"Recalculate Normals"*, Ctrl + N, Ctrl + Shift + N), or turning the "backface culling" off. You can find the appropriate checkbox *"Backface Culling"* at the material settings once you change the Blender UI mode (at the header, default is *"Blender Render"*) to *"Blender Game"*.

* **Smoothing works**. You can click *"Smooth"* or *"Flat"* on the whole mesh, you can use the "Auto Smooth" checkbox and *"Angle"* as well. **But do not use the <tt>Triangulate</tt> option at export** (it messes the smoothing, making the mesh always completely smoothed; yes, it's a bug in X3D exporter, it should not use the <tt>IndexedTriangleSet</tt> or it should split the vertexes). Note that if you don't export the explicit "Normals", you should make the ordering of your faces consistent (regardless if you use "backface culling" or not) by occasionally using the "Recalculate Normals" (Ctrl + N) feature.

* **"Vertex painting" is not supported**.

* **Points and spot lights are exported OK. Directional light ("sun") is incorrect in official exporter version.** Use our exporter version from http://castle-engine.sourceforge.net/blender.php to have <tt>DirectionalLight</tt> working OK.

* **Camera is exported, but it's gravity up vector will be messed up**. It is exported is such way that the gravity up vector (which is also used as the main rotation axis in some camera modes) will be set to whatever is the camera's current up vector (instead of being controlled independently from camera up). In view3dscene, use the *"Navigation -> Walk mode settings -> Change gravity up..."* to fix it (input <tt>0 1 0</tt> if +Y vector is your up).

* **Modifiers are exported OK**. So you don't need to *"Apply"* modifiers like *Mirror* or *Subdivision Surface* before exporting.

* **Other small improvements of our exporter version from http://castle-engine.sourceforge.net/blender.php**:
  * Exports *Clamp X / Y* texture settings. Useful when you don't want your texture to "repeat".
  * Exports "Shadeless" material (only emit color) in a way that activates an optimized "shadeless" rendering path in *Castle Game Engine*.