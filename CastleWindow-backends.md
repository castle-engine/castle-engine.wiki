When [creating a window for Castle Game Engine rendering](https://castle-engine.io/manual_window.php) you can use:

* [TCastleControlBase](https://castle-engine.io/apidoc-unstable/html/CastleControl.TCastleControlBase.html) component, which is a regular visual component you drop on a Lazarus/Delphi form.
* Or [TCastleWindowBase](https://castle-engine.io/apidoc-unstable/html/CastleWindow.TCastleWindowBase.html) class, which is our own independent class to show a window with an OpenGL(ES) context suitable for *Castle Game Engine* rendering.

The `TCastleWindowBase` has a number of alternative *backends*, using different libraries underneath to manage the window and OpenGL(ES) context properties. By default, we use a backend that is considered "best" for the current operating system you're compiling to, but you can override this choice by defining a symbol `CASTLE_WINDOW_xxx` at the compilation time. You can define this symbol in various places, e.g. [in CastleEngineManifest.xml file](https://github.com/castle-engine/castle-engine/wiki/CastleEngineManifest.xml-examples#compiler-options-and-paths).

Right now, we always use exactly one "backend", which is determined at the compile-time when you compile your application. In the future, we want to rework the CastleWindow infrastructure to enable you to use multiple backends, each backend in a separate unit, and (optionally) allow you to select the best backend at runtime.

Available backends:

* [WinAPI backend (CASTLE_WINDOW_WINAPI)](#winapi-backend-castle_window_winapi)
* [GTK backend (CASTLE_WINDOW_GTK_2)](#gtk-backend-castle_window_gtk_2)
* [Xlib (X11) backend (CASTLE_WINDOW_XLIB)](#xlib-x11-backend-castle_window_xlib)
* [Lazarus LCL backend (CASTLE_WINDOW_LCL)](#lazarus-lcl-backend-castle_window_lcl)
* [Android backend (CASTLE_WINDOW_ANDROID)](#android-backend-castle_window_android)
* [Library backend (CASTLE_WINDOW_LIBRARY)](#library-backend-castle_window_library)
* [Obsolete: DispmanX backend (CASTLE_WINDOW_DISPMANX)](#obsolete-dispmanx-backend-castle_window_dispmanx)
* [Template (CASTLE_WINDOW_TEMPLATE)](#template-castle_window_template)

# WinAPI backend (CASTLE_WINDOW_WINAPI)

The default backend on Windows. Looks native and supports everything.

By default it uses `wgl` to initialize OpenGL context. Can be also used (when symbol `OpenGLES` is defined) to initialize OpenGLES context using EGL. This way, you can test OpenGLES rendered on desktop Windows systems.

# GTK backend (CASTLE_WINDOW_GTK_2)

The default backend on most Unix systems, like Linux. Looks native and supports everything (except changing screen resolution, see below). Uses *GTK 2* combined with Xlib + `glX` or `EGL` (depending on whether you need OpenGLES).

At some point, this will be also available under `CASTLE_WINDOW_GTK` symbol. At some further point, we will add backend `CASTLE_WINDOW_GTK_3` and when it's stable, `CASTLE_WINDOW_GTK` will be equivalent to `CASTLE_WINDOW_GTK_3`.

History: at some point this was using GtkGlExt, and was portable to any system using GTK (even to Windows). This dependency was dropped however, this way our dependencies are simpler (not every system has GtkGlExt), and there was not practical usage of this backend outside of GTK+Xlib anyway.

# Xlib (X11) backend (CASTLE_WINDOW_XLIB)

An alternative backend useful on most Unix systems, like Linux. Doesn't depend on GTK, but in exchange doesn't provide nicely-looking menu bar and dialog boxes (but then, most games don't need them), and it's full-screen is realized using an obsolete method that doesn't allow to even switch applications with Alt+Tab. It's main strength is that it allows to optionally change screen resolution when starting the game, which is not possible with the GTK backend.

By default it uses `glX` to initialize OpenGL context. Can be also used (when symbol `OpenGLES` is defined) to initialize OpenGLES context using EGL. This way, you can test OpenGLES rendered on desktop Unix systems.

# Lazarus LCL backend (CASTLE_WINDOW_LCL)

Backend that uses Lazarus LCL to create a window. In turn, Lazarus LCL may use various widgetsets, like GTK, WinAPI, Cocoa, Carbon any many others. In practice, various things don't work perfectly using this backend, usually due to small problems/unfinished features in LCL. While this backend can work on any system supported by LCL, in practice this backend is most useful on macOS, to get a native-looking application through LCL Cocoa or (more stable) Carbon widgetsets. See [CGE on macOS notes](https://castle-engine.io/macosx_requirements.php).

# Android backend (CASTLE_WINDOW_ANDROID)

Backend using Android NDK cooperating with *Castle Game Engine* Android activity code. Used when you compile for Android, which you should always do using our [build tool](https://github.com/castle-engine/castle-engine/wiki/Build-Tool).

# Library backend (CASTLE_WINDOW_LIBRARY)

Backend to place *Castle Game Engine* rendering in a shared library. Useful for various cases, e.g. to "drive" Castle Game Engine rendering from another programming language. See `examples/library/`. Also, this is the only backend to use [Castle Game Engine on iOS](https://github.com/castle-engine/castle-engine/wiki/iOS).

# Obsolete: DispmanX backend (CASTLE_WINDOW_DISPMANX)

Use the Castle Game Engine on the Raspberry Pi under Linux (tested with Raspbian) without X or Wayland.

Obsolete: This is only available in a fork, and no longer maintained.

See [[DispmanX backend]] for details.

# Template (CASTLE_WINDOW_TEMPLATE)

A dummy backend that does nothing, but compiles. Can be used as a starting point when developing new CastleWindow backends.
