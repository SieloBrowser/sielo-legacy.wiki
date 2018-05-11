# Build Sielo
## Before starting
If you want to build Sielo, you must first check if you have all dependencies. To build Sielo you will need at least Qt 5.8 and OpenSSL 1.1. Qt can be downloaded and installed from [the official site](https://qt.io). For OpenSSL, their is a pre-compiled version in Sielo for *Windows* and *macOS* **only**. If you are using Linux, you should check your OpenSSL version.

When Qt is installed, you must change the paths in **all CMakeLits.txt** (the one at the root, the one in the Core directory and the one in the SNCompiler directory)

You must also have CMake installed. You can look at [the official site](https://cmake.org/).

Sielo can be compiled on Windows with MSVC **only**, macOS 10.11 or later and Linux.

## Compile Sielo
### With Visual Studio
First, you must open CMake. Then you can set the path  to the root CMakeLists in "Where is the source code". The second line edit correspond to the path where the .sln will be generated. I personnaly prefere to put it to the root but you can put it in a "build" folder if you want. Now you can click on "Configure" (choose the appropriate compiler) and "Generate". Here is how you CMake window should looks like (don't worry of all this red) : 

![Don't worry of all this red](https://sielo.app/images/wiki/compile/win_cmake.jpg)

> The screen is from Windows, but it works the same on macOS.

Now you have a Visual Studio solution generated that you can open in Visual Studio.

### With QtCreator
You simply have to open the root CMakeLists.txt in QtCreator as a project.

### With CLion
You simply have to open the root CMakeLists.txt in CLion as a project.

### In command line
Open a terminal in the root of Sielo and simple execute this command : `mkdir build && cd build && cmake .. && make -j2`

> On macOS, the `cmake` command is located in `Applications/Cmake.app/Contents/bin/cmake` !