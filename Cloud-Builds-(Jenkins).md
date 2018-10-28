We maintain an official [Cloud Builds (Jenkins)](https://jenkins.castle-engine.io/) server.

# Features Overview

On the server, you can build _Castle Game Engine_ projects in an automated fashion.

The service is completely free for <i>public open-source projects</i>. For closed-source projects, it is available as a reward for [supporting CGE on Patreon at a higher tier](https://www.patreon.com/castleengine). We also use it internally, to test CGE itself after every commit.

If you are interested in this, please send an email to Michalis Kamburelis: `michalis.kambi@gmail.com` . We will set everything up.

What it does:

* We automatically rebuild and package your game when you make a commit to SVN or GIT repository. You also get a web access to trigger the build *now*.

* We have a ready FPC/Lazarus build environment for Windows 32-bit, Windows 64-bit, Linux 64-bit (x86_64) and  Android. macOS is also available for projects that specifically ask for it. The FPC versions can be chosen for each build, any version supported by CGE (like 3.0.2, 3.0.4, fresh 3.3.1) is supported. So you can check whether your software compiles with all FPC versions that matter to you.

* The builds can use [Castle Game Engine latest stable release](https://castle-engine.io/), or [Castle Game Engine bleeding-edge version from GitHub](https://github.com/castle-engine/castle-engine/). In the latter case, each commit to CGE will also cause a rebuild of your project, so you always stay current.

* The builds can be done using CGE [build tool](https://github.com/castle-engine/castle-engine/wiki/Build-Tool). You can also use custom shell scripts, if you know your way around Unix shell scripting. In any case, I will help you set everything up, so don't fear!:)

* You can browse the build history of your projects, see which commits failed/succeeded to compile, download the packages from each build (latest build, or a historic one), see compilation logs and more. You can also get automatic email notification when a build fails.

* We can also automatically run tests of your game (e.g. you can use FpcUnit testing framework, built in FPC).

* We can also automatically generate API docs of your code (using FpDoc or PasDoc), and upload them somewhere.

* You can run [auto-generate-textures command of the build tool](https://github.com/castle-engine/castle-engine/wiki/Build-Tool#auto-generate-textures). All command-line utilities (used internally by the build tool, e.g. NVidia Texture Tools) are already installed for you.

# Using it

## Configure and view the job in Jenkins (web view)

Login to https://jenkins.castle-engine.io/ with the username/password Michalis send you :)

TODO

## Configure what commands are executed to do the job (Jenkinsfile)

TODO