### Introduction

SSC can be built from the *nix command line or Visual Studio 2019.

WARNING: expect to have to go into the various build files and change the locations of include files and libraries. I intend to release a system independent build at some point (probably using CMake), but this isn’t ready yet. Fortunately, SSC only depends on boost, so the dependencies aren’t so nasty to massage.

### dependencies

Before you can build SSC, you must install and build the [boost libraries](https://boost.org/). I use version 1.72; similar versions will probably work. You may find you have a copy installed on your system as a matter of course, or by using a common package installed. Alternatively, you can download it from the [boost website](https://boost.org/), and follow the instructions there on how to build it.

### Windows 10 x64

To build from Visual Studio 2019, open ssc.sln, and build the x64 version. You can build the x32 version, but unfortunately, it can only analyse small files (that's a bug). The [community edition of Visual Studio 2019 is a free download](https://visualstudio.microsoft.com/vs/community/).

### Macos

The source includes makefiles to compile ssc under MacOS Catalina or High Sierra.

If you’ve not built software from the command line before, you will probably need to install the [Command Line Tools](https://stackoverflow.com/questions/9329243/how-to-install-xcode-command-line-tools). Having done so, create a link to the appropriate makefile, for example:

`ln -s catalina-clang-makefile makefile`

then compile SSC, thus:

`make`

If everything works correctly, then the makefile will compile all the modules, and run a series of tests, with a final result at the very end saying no failures. Having said that, given SSC is pre–alpha, don’t be too surprised to see some warnings or some final test errors.

### Centos 8

This is similar to MacOS above, except you may need to install a C++ compiler and accompanying components first. First, you must install the appropriate devtools, then the compiler. Many sites out there describe how to do this, [including this one](https://computingforgeeks.com/install-gcc-and-development-tools-on-rhel-8-centos-8/). SSC can be built with both the GCC and Clang compilers.

Once you have installed the compiler, you should link the makefile, such as:

`ln -s centos-gcc-makefile makefile`

and compile in the normal way:

`make`
