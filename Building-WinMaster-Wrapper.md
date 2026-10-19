## Prerequisites
To build WMW, start by obtaining the following prerequisites:
- Visual Studio 2022 on a Windows system.
- The project source files (under branch "main").
- Your MSVC lib and include directories.

## Building the library
1. Navigate to and open the source's .sln.
2. Near the top toolbar, choose your desired version (release or debug) that suits your project type.
3. On the top toolbar, hit "build" → "clean solution" to make sure the output directory is empty and ready.
4. Make sure the architecture is set to your computer ISA and hit "build" → "build solution".
5. Once the build has finished, go back the root folder (the one with the .sln) in the windows explorer and navigate to "[Your ISA]" → "[debug or release]".
6. Move the .lib to your MSVC lib directory and the .h to the include directory.

## Linking the library
Simply
```cpp
#include <WinMaster Wrapper.h>
```
and
```cpp
#pragma comment(lib, "WinMaster Wrapper.lib")
```