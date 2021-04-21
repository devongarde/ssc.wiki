### Introduction

SSC can be built from the *nix command line or Visual Studio 2015/2017/2019.

The build subdirectory is **recipe** (a nod to [Vernor Vinge](https://en.wikipedia.org/wiki/A_Fire_Upon_the_Deep)) then **tea** (for [builders' tea](https://en.wikipedia.org/wiki/Builder%27s_tea)).

#### dependencies

Before you can build SSC, you must install and build the [boost libraries](https://boost.org/). The minimum is version 1.71. You may find you have a copy installed on your system as a matter of course, or by using a common package installed. Alternatively, you can download it from the [boost website](https://boost.org/), and follow the instructions there on how to build it.

#### environment variables

Both build systems need some environment variables set up:

* **SSCPATH** to point to the SSC root directory (the one containing recipe and the licence info)
* **ICU_PATH** to point to the ICU library source root directory (https://icu-project.org/)
* **BOOST** to point to the boost directory, the one containing the subdirectories **boost** and **stage** (created once boost is built). This may not be necessary if your systems has the boost libraries installed in the standard place, whatever that is.  (https://boost.org/)

#### windows

To build from Visual Studio, open the appropriate **ssc.sln**, and build. The [community edition of Visual Studio 2019 is a free download](https://visualstudio.microsoft.com/vs/community/). Note the 32 bit version of SSC is unsuitable for large sites. 

#### Unix

SSC can be built using [CMake](https://en.wikipedia.org/wiki/CMake) version 3.11 or better. If it's not installed on your system, you should be able to grab it using your systems package installer. You'll also require a C++ 17 compiler, such as a recent version of gcc or clang. Unzip, then issue the following commands in the unzipped directory:

```
cmake .
make
ctest
make install
```

Note that some systems might require you to run `gmake,` not `make`. CMake will inform you if that's the case.

Currently, the executables are installed in the ssc root directory itself. Soon, I expect to modify the process to install the executable in /opt/local/bin, once I'm confident that this directory exists on most unix flavours.

SSC is built and tested on 64bit intel/amd editions of MacOS Catalina & Big Sur, Centos 8, Ubuntu 20.10, and OpenBSD 6.8. It may run on other systems, but I've not got the kit to test it out.
