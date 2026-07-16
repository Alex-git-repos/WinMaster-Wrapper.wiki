## Classes
WMW comes with multiple classes, each representing a window. There is:
- MainWindowClass
- TextWindowClass
- ButtonWindowClass
- ListBoxClass
- BasicEditControlClass
- BasicFontClass
The first 5 classes are window containers, while the last is a font container.
## Constructors
The MainWindowClass class has its own constructor to initialize its internal objects:
```cpp
MainWindowClass(HINSTANCE hInstance, LPCWSTR lpszReg, WNDPROC pWndProc) : hInstanceHandle{ hInstance }, lpszClassReg{ lpszReg }, pWndProcPtr{ pWndProc }, hWndHandle{ NULL }, WndClass{} {
	WndClass.lpszClassName = lpszClassReg;
	WndClass.lpfnWndProc = pWndProcPtr;
	WndClass.hInstance = hInstanceHandle;
}
```
The other window container classes share the following constructor, with their respective class names and classes filled in:
```cpp
// Note: this is not supposed to be a lambda. The bracketed content is simply a representation of the "other" classes
[class name](HINSTANCE hInstance, HWND hParent) : hInstanceHandle{ hInstance }, hParentHandle{ hParent }, lpszClassReg{ L"[class]" }, hWndHandle{ NULL } {
	return;
}
```
Thus, you can construct a MainWindowClass object by writing:

`
MainWindowClass [name of object](hInstance, lpszReg, pWndProc);
`


Similarly, you can construct the other windows as such:

`
[class name] [name of object](hInstance, hParent);
`

The font class (BasicFontClass) has an entirely different constructor and thus initialization:
```cpp
// Constructor
BasicFontClass(UINT nSz, LPCWSTR lpszFName) : pxSizing{ nSz }, lpszFontName{ lpszFName }, hFont{ NULL } {
	return;
}
// Example use
BasicFontClass FontObject(nSz, lpszFName);
```
## See next
- [Displaying the Main Window](https://github.com/Alex-git-repos/WinMaster-Wrapper/wiki/Displaying-the-Main-Window)