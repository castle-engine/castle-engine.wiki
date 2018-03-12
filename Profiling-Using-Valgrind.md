# How to "profile" (analyze time and memory usage) your Castle Game Engine applications

Table of Contents:
* [Intro](#intro)
* [Compiling](#compiling)
* [Analyze speed](#analyze-speed)
* [Analyze memory usage](#analyze-memory-usage)

## Intro

Most of this description actually applies to any program compiled using [FPC](https://www.freepascal.org/), not just _Castle Game Engine_.

Note that this document is just a summary. Your real guide should be the documentation of FPC, Valgrind and Valgrind/Callgrind manual:

- http://valgrind.org/docs/manual/cl-manual.html
- http://wiki.lazarus.freepascal.org/Profiling

## Compiling

If you use our [[Build Tool]], just recompile your project like this:

```
castle-engine clean
castle-engine compile --mode=valgrind
```

Otherwise, configure your compilation options to 

- Make sure to use these options:

    - You MUST use -gv option, this adds stuff necessary for valgrind.
    - You SHOULD use -gl (line info) to get line number information.
    - You SHOULD NOT use -Xs (strip debug info), it would strip useful function info from your exe.

- With the exception of the options mentioned above, everything else should be configured like for a _release_ build. Otherwise you may find serious "time eaters" in code related to range or overflow checking, and they will skew your results. You want to profile the application version that you release to users, which should have range/overflow checks turned off (for maximum speed). See [here for a description what are range and overflow checks](https://github.com/michaliskambi/modern-pascal-introduction/wiki/What-are-range-and-overflow-checks-%28and-errors%29-in-Pascal).

- If you compile on the command-line using direct `fpc ...` command and `@castle-fpc.cfg` file, then you can apply the options indicated above inside the `castle-fpc.cfg`. Search `castle-fpc.cfg` for Valgrind options and uncomment them. Be sure to also comment out `-Xs`.

- Make sure to recompile all the units. Call `make clean` or `castle-engine clean` or whatever other command you use to force recompiling all the code. Otherwise, you will not get profiling info inside some routines.

## Analyze speed

Use valgrind's `callgrind` tool.

Note that running program through callgrind adds an enormous slowdown, especially with instrumentation (this is when actual measurements take place). So it's advised to start without instrumentation, and only turn it on
for the interested code part.

```
valgrind --tool=callgrind --instr-atstart=no ./my-program

# from other shell:
callgrind_control -i on
callgrind_control -i off

# investigate the report:
kcachegrind
```

## Analyze memory usage

Use valgrind's `massif` tool.

Run like

```
valgrind --tool=massif --run-libc-freeres=no ./my-program
```

There are some more useful Valgrind options, we have them in massif_fpc script in https://github.com/castle-engine/cge-scripts/blob/master/massif_fpc . So just get https://raw.githubusercontent.com/castle-engine/cge-scripts/master/massif_fpc , place it in your `$PATH`, and then execute

```
massif_fpc ./my-program
```

Afterwards investigate the resulting massif.out.xxx file, by

```
ms_print massif.out.xxx
```
