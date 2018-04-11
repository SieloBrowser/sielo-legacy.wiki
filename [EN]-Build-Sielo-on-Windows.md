Welcome to this guide ! Here are all the steps to build Sielo under Windows.
First you **must** have install Microsoft Visual C++ 2015 or Microsoft Visual C++ 2017 compiler (yhey are embed with Visual Studio) and Qt 5.8 or newer.

This guide will show you how to build Sielo with QtCreator and CLion since Sielo was made with CLion using Qt.

## QtCreator
First, you should open the project. You can go to `File -> Open file or project` and select `CMakeList.txt` **in the root** (not the one in the `Core` folder). 

Now you must open `CMakeList.txt` and `Core/CMakeList.txt`. Just comment (by adding a `#` at the begining of the line) lines like `set (CMAKE_PREFIX_PATH "...")`. Also, change `x64` to `x86` if you want to compile in 32bit instead of 64bit.

> At this step you can have an issue like `Generator: execution of make failed. Make command was: "jom" "/NOLOGO" "cmTC_e20a3\fast"`. That mean you have both MSVC 2017 and MSVC 2015 installed, so use MSVC 2017 kit and all issues will be done ! If you absolutely want to use VC++ 2015, check on Google.

Now you can just build Sielo ! If you have issue, you can open an issue on the repository.

