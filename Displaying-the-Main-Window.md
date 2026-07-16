To display the window, under WinMain or wWinMain, write something along the lines of:
```cpp
MainWindowClass MainWnd(hInstance, L"Sample Class", WndProc); // Make sure that you have written or will write a window procedure
MainWnd.RegisterClass(); // Register the class name "Sample Class"

// Create a position using default values
auto nPosCombined{MainWnd.CombinePosArgs(/*X*/ cpaUseDefault, /*Y*/ cpaUseDefault, /*Width*/ cpaUseDefault, /*Height*/ cpaUseDefault);

// Create a style argument using style "WS_OVERLAPPEDWINDOW" and no extra styles (NULL)
auto nStylesCombined{MainWnd.CombineStyleArgs(/*Styles*/ WS_OVERLAPPEDWINDOW, /*Extended styles*/ NULL)};

MainWnd.GenerateWindow(/*Styles*/ nStylesCombined, /*Pos*/ nPosCombined, /*Window title*/ L"Tester", /*Menu handle*/ NULL, /*App state data ptr*/ NULL);

MainWnd.DisplayWindow(/*Display args*/ nCmdShow);

// Message loop (not shown)