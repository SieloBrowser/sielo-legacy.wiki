# Build Sielo
## Before starting
If you want to build Sielo, you must first check if you have all dependencies. To build Sielo you will need at least Qt 5.8 and OpenSSL 1.1. Qt can be downloaded and installed from [the official site](https://qt.io). For OpenSSL, their is a pre-compiled version in Sielo for *Windows* and *macOS* **only**. If you are using Linux, you should check your OpenSSL version.

You must also have CMake installed. You can look at [the official site](https://cmake.org/).

Sielo can be compiled on Windows with MSVC **only**, macOS 10.11 or later and Linux.

## Compile Sielo
### On Windows
#### With Visual Studio
First, you must open CMake. Then you can set the path  to the root CMakeLists in "Where is the source code". The second line edit correspond to the path where the .sln will be generated. I personnaly prefere to put it to the root but you can put it in a "build" folder if you want. Now you can click on "Configure" (choose the appropriate compiler) and "Generate". Here is how you CMake window should looks like (don't worry of all this red) : 

![Don't worry of all this red](https://sielo.app/images/wiki/compile/win_cmake.jpg)

Now you have a Visual Studio solution generated that you can open in Visual Studio.