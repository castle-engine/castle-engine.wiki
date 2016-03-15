The engine contains a simple tool to design curves (piecewise cubic Bezier curves). It is located in <code>castle-engine/tools/castle-curves</code> engine directory. The created curves can be saved into a simple XML format and loaded into your own Castle Game Engine programs and used for any purpose (for example as a track along which something moves).

Creating and editing curves
===

For many commands and their key shortcuts, see the program's menu. Use mouse to create and edit curve points:

<dl>
  <dt>Right mouse button click</dt>
  <dd><b>Add new</b> curve point. If some curve and point were selected,
    the new point is added to the selected curve <i>after the selected point</i>.
    Otherwise, a new new curve with one point is created.
    So if you want to start creating 2nd curve, just deselect all
    (key <b>N</b>) and press right mouse button.

  <dt>Left mouse button click</dt>
  <dd><b>Select</b> control point (and it's curve).

  <dt>Dragging with left mouse button</dt>
  <dd><b>Move</b> selected point.
    Hold <i>Shift</i> key to move whole selected curve.
    The smallest drags are ignored at the begging, so we avoid accidental drags when selecting, don't worry:)
</dl>

Use keys + and - to smoothly zoom in/out. Use Home to reset zoom to zero.

Hint: use a reference image (menu <i>Background-&gt;Load</i>) to fit your curve nicely to your use. By default we show a simple image with a helpful grid.

<!--
<p>For a whole lifetime, you can have one selected curve and one selected
point on that curve.
-->

<p><i>Save</i> and <i>open</i> menu commands store curves list in a simple XML file.
You can use it to load your designed curves into your
Castle Game Engine programs, see below.

Requirements
===

It's a GUI program, so it requires common libraries necessary by our engine:

* libpng, zlib (to read PNG background)
* Linux: GtkGLExt
* Mac OS X requirements are listed here: http://castle-engine.sourceforge.net/macosx_requirements.php

You can download Windows DLLs from the engine page: http://castle-engine.sourceforge.net/engine.php

Using curves in your own programs
===

* Use <code>TCurveList.LoadFromFile</code> to open an XML file with a list of curves. 
* Or use <code>TCurve.LoadFromFile</code> to easily load the fist curve from given XML file. 
* Then use your curves for whatever purpose you like, first of all use the <code>TCurve.Point(T)</code> method.
* In general, valid range for T should be obtained from <code>TCurve.TBegin</code>, <code>TCurve.TEnd</code> properties, but in case of castle-curves tool, you know that valid range for T is always just [0..1].

See the example below:

```pascal
uses SysUtils, CastleVectors, CastleFilesUtils, CastleCurves;
var
  FirstCurve: TCurve;
  Curves: TCurveList;
begin
  FirstCurve := TCurve.LoadFromFile(ApplicationData('my_curves.xml'));
  try
    // That's it, you loaded the 1st curve from XML file.
    // Write some initial curve points.
    Writeln(VectorToNiceStr(FirstCurve.Point(0.0)));
    Writeln(VectorToNiceStr(FirstCurve.Point(0.1)));
  finally FreeAndNil(FirstCurve) end;

  { in more complicated scenarios, my_curves.xml may keep many curves
    inside. Load them like this: }

  Curves := TCurveList.Create(true { free objects });
  try
    Curves.LoadFromFile(ApplicationData('my_curves.xml'));
    if Curves.Count = 0 then
      raise Exception.Create('No curves defined in file');
    FirstCurve := Curves[0];
    // That's it, you have the 1st curve from XML file.
    // Write some initial curve points.
    Writeln(VectorToNiceStr(FirstCurve.Point(0.0)));
    Writeln(VectorToNiceStr(FirstCurve.Point(0.1)));
    Writeln(VectorToNiceStr(FirstCurve.Point(0.2)));
  finally FreeAndNil(Curves) end;
end.
```
