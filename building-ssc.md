### Introduction

SSC can be built from the *nix command line or Visual Studio 2019.

The build subdirectory is **recipe** (a nod to [Vernor Vinge](https://en.wikipedia.org/wiki/A_Fire_Upon_the_Deep)) then **tea** (for [builders' tea](https://en.wikipedia.org/wiki/Builder%27s_tea)).

#### dependencies

Before you can build SSC, you must install and build the [boost libraries](https://boost.org/). The minimum is version 1.71. You may find you have a copy installed on your system as a matter of course, or by using a common package installed. Alternatively, you can download it from the [boost website](https://boost.org/), and follow the instructions there on how to build it.

#### environment variables

Both build systems need some environment variables set up:

* **SSCPATH** which must point to the SSC root directory (the one containing recipe and the licence info)
* **BOOST** which must point to the boost directory, the one containing the subdirectories **boost** and **stage** (created once boost is built). This may not be necessary if your systems has the boost libraries installed in the standard place, whatever that is.

#### win 10 x64

To build from Visual Studio 2019, open **ssc.sln**, and build the x64 version. You can build the x32 version, but unfortunately, it can only analyse small files (that's a bug). The [community edition of Visual Studio 2019 is a free download](https://visualstudio.microsoft.com/vs/community/).

I've only built and run SSC on windows 10. I see no reason why it wouldn't build and run on other versions of Windows.

#### Unix

SSC is built using [CMake](https://en.wikipedia.org/wiki/CMake) version 3.11 or better. If it's not installed on your system, you should be able to grab it using your systems package installer. Then navigate to the build directory, issue the following commands:

```
cmake .
make
ctest
make install
```

Note that some systems might require you to run `gmake,` not `make`. CMake will inform you if that's the case.

Currently, the executables are installed in the ssc root directory itself. Soon, I expect to modify the process to install the executable in /opt/local/bin, once I'm confident that this directory exists on most unix flavours.


