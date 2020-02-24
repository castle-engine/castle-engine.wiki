# How to detect memory leaks using HeapTrc

## Intro

While not all memory leaks result in severe consequences, they usually indicate unsafe code organization and may be result of more extensive bugs. Therefore it is highly recommended to keep the code clean of memory leaks. This is where a very useful Free Pascal unit [HeapTrc](https://www.freepascal.org/docs-html/rtl/heaptrc/index.html) can help by enabling developers to debug run-time memory allocation and deallocation.

## Using HeapTrc in Castle Game Engine

No special actions are required to enable HeapTrc to be used with Castle Game Engine. You should not include HeapTrc in the `uses` section, but use compiler switch `-gl -gh` or `-glh` instead. You can use only `-gh` compiler switch, however, it shows less backtrace information. Note that `HeapTrc` is enabled by default in Lazarus _Debug_ mode, which can be created and set in Project Options.

By default, `HeapTrc` will monitor all memory allocation and deallocation events during the program execution and will provide a thorough report after the execution stops in a regular way or due to an exception, unless the application process was killed by OS.

## Routing HeapTrc output to a file

By default, `HeapTrc` output is dumped into standard output (on *Nix systems and on console Windows applications). However, for Windows GUI applications, the `HeapTrc` output is shown as a series of modal popup windows and can be very tedious to work with in case the output is extensive.

This behavior can be changed by explicitly requesting to dump `HeapTrc` output to a file by using [SetHeapTraceOutput](https://www.freepascal.org/docs-html/rtl/heaptrc/setheaptraceoutput.html) procedure. E.g. add `SetHeapTraceOutput(URLToFilenameSafe(ApplicationConfig('heaptrc.log')));` in main project source file.

Note, that as this way the `HeapTrc` would not be shown explicitly after the program exits, the developer has to remember to analyze this file manually to check if there are any memory leaks.