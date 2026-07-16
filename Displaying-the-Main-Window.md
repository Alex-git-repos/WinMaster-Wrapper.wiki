To display the window, under WinMain or wWinMain, the following code demonstrates a typical example on going about this:
```cpp
MainWindowClass MainWnd(hInstance, L"Sample Class", WndProc); // Make sure that you have written or will write a window procedure
MainWnd.RegisterClass(); // Register the class name "Sample Class"

// Create a position using default values
auto nPosCombined{MainWnd.CombinePosArgs(/*X*/ cpaUseDefault, /*Y*/ cpaUseDefault, /*Width*/ cpaUseDefault, /*Height*/ cpaUseDefault)};

// Create a style argument using style "WS_OVERLAPPEDWINDOW" and no extra styles (NULL)
auto nStylesCombined{MainWnd.CombineStyleArgs(/*Styles*/ WS_OVERLAPPEDWINDOW, /*Extended styles*/ NULL)};

MainWnd.GenerateWindow(/*Styles*/ nStylesCombined, /*Pos*/ nPosCombined, /*Window title*/ L"Tester", /*Menu handle*/ NULL, /*App state data ptr*/ NULL);

MainWnd.DisplayWindow(/*Display args*/ nCmdShow);

// Message loop (not shown)
```
## Step-by-step
First, initialize the window container:
```MainWindowClass MainWnd(hInstance, L"Sample Class", WndProc);```
This initializes a MainWnd object with you instance handle, your window class, and your window procedure.

This next step is VERY important, and personally has caused me much trouble:

```cpp
// Register the class
MainWnd.RegisterClass();
```
If you forget this step, window creation WILL fail and return a HWND of NULL.

As seen in the full window-creation snippet, you should combine your dimensions and styles using this syntax:

```cpp
ULONG64 nPos{MainWnd.CombinePosArgs(cpaUseDefault, cpaUseDefault, cpaUseDefault, cpaUseDefault)};
ULONG64 nStyles{MainWnd.CombineStyleArgs(WS_OVERLAPPEDWINDOW, NULL);
```
The point of CombinePosArgs() and CombineStyleArgs() are to bit-pack all of your arguments, minimizing overhead and simplifying the parameters for GenerateWindow(). The ```cpaUseDefault``` constexpr simply tells GenerateWindow() to use the WIN32 macro "CW_USEDEFAULT", so the internal CreateWindowEx call will use reasonable sizing option for the overlapped window. It is worth noting that CW_USEDEFAULT and thus cpaUseDefault are only valid for WS_OVERLAPPEDWINDOW style windows.

Finally, call GenerateWindow() with your args, then display the window with DisplayWindow():

```cpp
MainWnd.GenerateWindow(nStyles, nPos, L"Title", NULL, NULL);
MainWnd.DisplayWindow(nCmdShow);
```

## See Next
- [Using Child Window Classes](https://github.com/Alex-git-repos/WinMaster-Wrapper/wiki/Using-Child-Window-Classes)