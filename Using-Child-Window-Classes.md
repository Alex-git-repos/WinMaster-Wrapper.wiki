The child window classes, referred to earlier as the "other classes," are different in the way they are initialized and activated. This is an example program for generating a ButtonWindowClass button:

```cpp
ButtonWindowClass ButtonWnd(/*Instance handle*/ hInstance, /*Parent handle*/ hParent); // If you do not include the parent handle, you can enter it in later.
/* No parent handle*/
ButtonWindowClass ButtonWnd(hInstance);
ButtonWnd.GetParentHandle() = hParent;
/* End */

auto nPosCombined{ButtonWnd.CombinePosArgs(10, 10, 90, 30)};
auto nStylesCombined{ButtonWnd.CombineStyleArgs(dwDefaultButtonStyle, 0);

// Registering the class is not necessary, so there is no RegisterClass() member.
ButtonWnd.GenerateWindow(/*Styles*/ nStylesCombined, /*Dimensions*/ nPosCombined, /*Button text*/ L"Button Text", /*Control ID*/ 1000);
ButtonWnd.DisplayWindow();
```

## A General Note
Different class have different constructors, GenerateWindow()s, and internal variable retrieval functions. These will not be further detailed in the Wiki, so I suggest poking around in the source code.

## See Next
- [Feedback & Contributions, + Potential New Features](https://github.com/Alex-git-repos/WinMaster-Wrapper/wiki/Feedback-&-Contributions,---Potential-New-Features)