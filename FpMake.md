# Compilation using FpMake

You can compile and install _Castle Game Engine_ units using FPC `fpmake` / `fppkg`.

Note that most users are probably more interested in [compiling using CGE editor or build tool, or using Lazarus](https://castle-engine.io/documentation.php). However, the compilation and installation using `fpmake` / `fppkg` is also fully supported.

# Using FpMake

In short: use the `fpmake.pp` file in CGE top-level directory, and follow standard <a href="http://wiki.freepascal.org/FPMake">FpMake</a> and <a href="http://wiki.freepascal.org/fppkg">fppkg</a> docs.

Using pure fpmake, this looks like this:

```
fpc fpmake.pp
./fpmake
./fpmake install
```

If you have an error _Could not find unit directory for dependency package "rtl"_, then you need to pass `--globalunitdir=xxx` command-line option to both `fpmake` invocations. (Documentation claims that also `$FPCDIR` environment variable should work, but for me it only worked in FPC 2.x, and stopped at 3.x.)

Instead of doing `install` command, you could also manually modify your <code>fpc.cfg</code> file to add the necessary unit path, like <code>-FuXxx/castle_game_engine/units/x86_64-linux</code>.
