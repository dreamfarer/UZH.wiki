## UnboundLocalError

This error commonly occurs when you work with a global scoped variable in a function.  You may use global variables in functions, but if you reassign it in the same function AFTER using it, you will cause an error because it assumes you're working with function scoped variables.
#### Examples
This is working as intended
```
x = 5
def func():
    print(x) #prints 5
func()
```
This also works, but it will print 10.
```
x = 5
def func():
    x = 10
    print(x) #prints 10
func()
```
This causes an error
```
x = 5
def func():
    print(x) #??? which variable are you referencing here
    x = 10
func()
```