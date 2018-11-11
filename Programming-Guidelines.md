Width limit of 80 characters.

Tabs are used for indentation
Spaces are used for alignment

```
	void KeyCB(GLFWwindow* _window, int key, int scancode, int action,
	           int mods);
```

Width comes before height

Naming convention:
* functions: `fooBar();`
* variables: `fooBar;`
* Members: `fooBar;`
* Methods: `FooBar();`
* Class: `FooBar;`

in *.cpp gaps after bottom of function only when moving to different category of functions/methods

ptr * are on the side of the type (eg int* x; not int *x;)

Methods definitions should be in the same order as their declarations

All default constructors are the ones that would be used in the NES. Any
others may require additional setup before use.