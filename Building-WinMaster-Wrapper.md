# Building WinMaster Wrapper

## Prerequisites
To build WMW, start by obtaining the following prerequisites:
- Visual Studio 2022 on an x64 system (This library is x64 only).
- The project source files (under branch "main").
- Your MSVC lib and include directories.

## Building the library
1. Open the source's .sln with VS.
2. Near the top toolbar, choose your desired version (release or debug) that suites your project type.
3. On the top toolbar, hit "build" → "clean solution" to make sure the output directory is empty and ready.
4. Make sure the architecture is set to x64 and hit "build" → "build solution".
5. Once the build has finished, go back the root folder (the one with the .sln) in the windows explorer and navigate to "x64" → "[debug or release]".
6. Locate TestApp.exe, and open it to verify that there are no bugs (note that TestApp.exe does not use the lib file, just the initial headers, so it is not testing your library compilation).
7. Move the .lib to your MSVC lib directory and the .h to the include directory.

## Including the library
Simply
```cpp
#include <WinMaster Wrapper.h>
```
and
```cpp
#pragma comment(lib, "WinMaster Wrapper.lib")
```