# Definition

* To define a function, use def keyword and the arrow : `def <name>(param1, param2) -> <some code here>`
* You can omit the name, but in this case you have to call directly the function or to store it in a variable : `(def (param1) -> <some code here>)(<arg1>)` / `var somefunc = def (param1) -> <some code here>`
* Note that the args given and the variables created inside the function are deleted at the end of the function execution.
* Note that the variables created outside the function and before its definition are accessible inside the fonction, but modifications are not saved.
* There can be 0 parameters.

# Call

* Call your function simply with parenthesis with args inside like this : `func(arg1, arg2)`

# Examples

```
def foo(a, b) -> a*b - b
def bar(a, b) -> (a-1)*b
var c = 2
var d = 5
if foo(c, d) == bar(c, d) then var e = True else var e = False
```
In this case e = 1 :)