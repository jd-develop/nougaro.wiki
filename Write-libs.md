# Write libraries for Nougaro
You are a Nougaro developer, and you want to write an amazing library to inplement python amazing things in Nougaro? You're at the right place!!

# Write libs in Nougaro
## Requirements
You need to know how to code in Nougaro.

## Start coding
The file should be named "nameofthelib.noug" and be located in the "lib\_" folder in the Nougaro repository.

Simply write all your code. If you want something to be accessible when imported, **use the *`export`* keyword followed by an *identifier***.
If you want the variable to be exported with another name, use `export identifier as name`.

You can find examples of built-in modules written in Nougaro in the 'lib\_' folder.

# Write libs in Python
## Requirements
You need to know how to code in Python. Don't worry, that's easy ;)

## Start coding
The file should be named "nameofthelib\_.py" (the "\_" is VERY important!!)
The file will be placed in the 'lib\_' folder in the Nougaro repository.

Paste this generic code in your file:
```python
# -*- coding:utf-8 -*-
""" YourModuleName module

    YourModuleName is a module that do [...] and [...] and also [...].
"""
# IMPORTS
# nougaro modules imports
from lib_.lib_to_make_libs import *  # useful stuff to make libs.
# built-in python imports
# here put the useful python imports your module will need ;)
```

### Lib with constants
If your lib contains constants, you can add them to the code, outside any class.

Use `py2noug` function imported from `lib_to_make_libs` to convert Python values to Nougaro values.

Python types that can be converted into Nougaro values are: `str`, `int`, `float`, `bool` (which is converted to 0 or 1), `list`, `tuple` (converted into list), `None`. Other types will return generic value `Value`, which you can't make anythting with...

Example:
```python
AMAZING_CONSTANT = py2noug(3)   # will be Number(3), type 'int'
ANOTHER_AMAZING_CONSTANT = py2noug("Hello world :)")  # will be String("Hello world :)"), type 'str'
```

(py2noug is imported in `lib_to_make_libs`)

### Lib with functions
If you want functions in your lib, paste this code in your file (replace the generic names/texts with appropriate things):
```python
class YourModuleName(Module):
    """ YourModuleName Module """
    def __init__(self, function_name):
        super().__init__("your_module_name", function_name, "https://link_to_report_bugs.com (not required)")

    def copy(self):
        """Return a copy of self"""
        copy = YourModuleName(self.name)
        return self.set_context_and_pos_to_a_copy(copy)
```

Then, to add a function, add a method in this class following this syntaxm

```python
    def execute_your_module_name_functionName(self, context):
        """ Docstring (optional) """
        ...
    
    execute_your_module_name_functionName.param_names = ['parameter_1', 'parameter2']
    execute_your_module_name_functionName.optional_params = ['optional_parameter_1']
    execute_your_module_name_functionName.should_respect_args_number = True
```

* `param_names` and `optional_params` should be a `list[str]`.
* `should_respect_args_number` is a bool. It is `True` when the number of given arguments should match with the number of parameters, and `False` if not.

You can then add code in your function.

### Get arguments
To get the arguments given by the user in your functions, use
```python
    context.symbol_table.getf("identifier")
```
Replace the identifier by the one you given to the parameter.

Please don’t use `.get` symbol table method, it does NOT work in modules (even if it looks like) and should NOT be used. (This method looks for the name also in parent symbol table, so if an optional param is not given but the user defined a variable with that name, it will be taken as the value for that param, which is not what we want)

### Values
**WATCH OUT!!** You often have to switch between Nougaro and Python values! To convert python to nougaro values, use `py2noug` function. To convert nougaro to python values, use `noug2py`. Both functions are imported from `lib_to_make_libs`.

### What to return? Values and errors.
If you don't need to return anything, simply use `return RTResult().success(NoneValue(False))`.

**Return errors**: Oops! It crashed! How to say it to the user under a good shape?
Simply use this syntax:
```python
    return RTResult().failure(NameOfTheError(
        self.pos_start, self.pos_end,
        "error message.",
        context
    ))
```

If the user gave you a value with an incorrect type, use:
```python
    return RTResult().failure(RTTypeErrorF(
        bad_argument.pos_start, bad_argument.pos_end,
        "first/second/third…", "name of the function", "type that should be found", bad_argument,
        context
    ))
```
Replace `"first/second/third…"` by the actual index of the argument. If it is the first argument, put `"first"`, et cætera.

You can replace `self` by any Nougaro value, such as your arguments.

For example, in the lib `math`:
```python
    if value.value < 0:  # we check if the value is greater than (or equal to) 0
        return RTResult().failure(RTArithmeticError(
            value.pos_start, value.pos_end,
            "first argument of built-in module function 'math.sqrt' must be greater than (or equal to) 0.",
            exec_context
        ))
```

All the errors available in a Module:
* `RunTimeError`: basic run-time error
* `RTIndexError`: IndexError
* `RTArithmeticError`: ArithmeticError
* `RTNotDefinedError`: NotDefinedError
* `RTTypeErrorF`: TypeError (you give a Number but you need a String)
* `RTFileNotFoundError`: FileNotFoundError
* `RTAssertionError`: AssertionError (not useful in libs...)

**Return values**: To return a *nougaro* value, use
```python
return RTResult().success(value)
```

To return a *python* value, use
```python
return RTResult().success(noug2py(value))
```

## `WHAT_TO_IMPORT` : DO NOT forget that one!!
When you have finished coding your amazing lib, create the `WHAT_TO_IMPORT` dict. It tells to the Nougaro Interpreter what should be imported and with which name. Follow this syntax:
```python
WHAT_TO_IMPORT = {
    "name_of_a_constant": IDENTIFIER,
    "name_of_a_function": YourModuleName('function_name'),
}
```

## Custom errors
To use a custom error in your code, simply copy-paste this code:
```python
class YourErrorName(RunTimeError):
    """YourErrorName is an error that can be triggered ONLY via functions in this module."""
    def __init__(self, pos_start, pos_end, details, context: Context):
        super().__init__(pos_start, pos_end, details, context, rt_error=False, error_name="YourErrorName")
        self.context = context
```

Then, call it like any other errors (like [this](https://github.com/jd-develop/nougaro/wiki/Write-libs#what-to-return-values-and-errors))

### Example: `RTStatisticsError` in built-in lib `statistics`
```python
class RTStatisticsError(RunTimeError):
    """StatisticsError is an error that can be triggered ONLY via functions in this module."""
    def __init__(self, pos_start, pos_end, details, context: Context):
        super().__init__(pos_start, pos_end, details, context, rt_error=False, error_name="StatisticsError")
        self.context = context
```

## Examples
You can read builtin files stored in `lib_` folder to make you a good idea of what a nice-coded lib is ;)

## Here you go!
If you think that your lib is absolutly awesome, you can open a [PR](https://github.com/jd-develop/nougaro/pulls) to submit your idea. The best ideas will be implemented into vanilla Nougaro!
