# List of built-in functions
## Basics
* `print(str)` : prints str in console. Returns None. Example : `print("hello, world!")`.
* `print_ret(str)` : prints str in console and returns it. Example : `print_ret("hello, world!")`
* `input(text_to_display)` : inputs a str. `text_to_display` is optional.
* `input_int(text_to_display)` : inputs an int. `text_to_display` is optional.

## Types and Python `isinstance`
Note : Python `isinstance()` returns `True` if `value` is an object of the given type.
* `type(value)` : returns a str of the type. It can be 'str', 'int', 'float', 'list', 'func', 'built-in func'.
* `is_num(value)` : `isinstance(value, Number)`. Number is int and float.
* `is_str(value)` : `isinstance(value, String)`.
* `is_list(value)` : `isinstance(value, List)`.
* `is_func(value)` : `isinstance(value, BaseFunction)`. BaseFunction is BuiltInFunction and Function.
* `is_none(value)` : `isinstance(value, NoneValue)`. NoneValue is None.

## Type conversions
* `str(value)` : value to string
* `int(value)` : value to integer
* `float(value)` : value to float
* `list(value)` : value to list

## Lists operators
* `append(list, value)` : append value at the end of the list. Returns a list. If the list is a variable, modify the variable.
* `pop(list, index)` : delete value at given index. Returns a list. If the list is a variable, modify the variable.
* `extend(list1, list2)` : append to list1 the elements of list2. Returns list1. If list1 is a variable, modify the variable.
* `get(list, index)` : returns the element of the list at the given index
* `max(list, ignore_not_num)` : returns the maximum element of the list. Ignore other than numbers if `ignore_not_num` is `True`. `ignore_not_num` is optional (default : `False`)
* `min(list, ignore_not_num)` : returns the minimum element of the list. Ignore other than numbers if `ignore_not_num` is `True`. `ignore_not_num` is optional (default : `False`)

## Technical
* `exit(stop_code)` : just quits the interpreter. `stop_code` is optional.
* `clear()` : clears the screen. Returns None.
* `void()` : do nothing. Returns None.

## Mathematical functions
Please refer to [Mathematical functions](https://github.com/jd-develop/nougaro/wiki/Mathematical-functions-and-constants).