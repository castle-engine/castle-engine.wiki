You can read how the set the environment for deploying to [[Android]], and for deploying to [[iOS]] devices in a separate pages. This page describes the process when you want to use a single Mac computer to do both.

The main problem comes from the current state of the stable FPC release, when there are official FPC packages for macOS development (version 3.0.2) and cross compiler to iOS (version 3.0.3). And you have to manually compile the cross compiler for Android using FPC version 3.0.0.

We hope this process will simplify a lot after FPC releases new stable version (3.1.1?). You can also use [[fpcupdeluxe]] that does everything for you.

# Creating Android cross compiler

Cross compiler is not distributed as official package, so you need to compile it yourself. And you need FPC 3.0.0 for this (i.e. not 3.0.2) together with FPC sources for version 3.0.2.

1. Download and install [FPC 3.0.0 for macOS](https://sourceforge.net/projects/freepascal/files/Mac%20OS%20X/3.0.0/)
`fpc-3.0.0.intel-macosx.dmg`
2. Download and install [FPC 3.0.2 sources](https://sourceforge.net/projects/lazarus/files/Lazarus%20Mac%20OS%20X%20i386/Lazarus%201.6.4/)
`fpc-src-3.0.2-macosx.dmg`. You have to do this step when you want to run Lazarus on your computer anyway, so I recommend to download the sources from the official Lazarus distribution.

Create the cross compiler as described on our [[Android]](Android#fpc-for-android) page. Let's suppose you used the above packages, and installed them to default locations.

~~~~
cd /usr/local/share/fpcsrc
make clean crossall crossinstall OS_TARGET=android CPU_TARGET=arm CROSSOPT="-Cfvfpv3" INSTALL_PREFIX=$HOME/fpc_android
~~~~

# Install FPC 3.0.2

1. Download and install [FPC 3.0.2 for macOS](https://sourceforge.net/projects/freepascal/files/Mac%20OS%20X/3.0.2/)
`fpc-3.0.2.intel-macosx.dmg`
2. Download and install [FPC 3.0.3 cross iOS for macOS](https://sourceforge.net/projects/freepascal/files/Mac%20OS%20X/3.0.2/)
`fpc-3.0.3.intel-macosx.cross.ios.dmg`

You can also install [Lazarus](https://sourceforge.net/projects/lazarus/files/Lazarus%20Mac%20OS%20X%20i386/Lazarus%201.6.4/) at this moment.

# Putting everything together

Right now, you can compile to iOS without problems, we just need to "install" our compiled Android cross compiler.

Navigate to `/usr/local/lib/fpc`. The official packages install there, and you should have to see following directory structure:

~~~~
3.0.0   (not interesting for us anymore, can be deleted later)
3.0.2   (main 3.0.2 compiler with units for i386 and x86_64)
  +-- units/
        +-- i386-darwin/
        +-- x86_64-darwin/
  +-- fpmkinst/  (same structure as units/)
  +-- ppc386, ppcx64
3.0.3   (special version for compiling to iOS)
  +-- units/
        +-- aarch64-darwin/
        +-- arm-darwin/
        +-- i386-iphonesim/
        +-- x86_64-iphonesim/
  +-- fpmkinst/  (same structure as units/)
  +-- ppc386, ppcx64, ppcarm, ppca64
~~~~
