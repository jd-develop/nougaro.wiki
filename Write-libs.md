# Write libraries for Nougaro
You are a Nougaro developer, and you want to write an amazing library to inplement python amazing things in Nougaro? You're at the right place!!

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
```

### Lib with constants
If your lib contains constants, you can imply add them to the code, outside any class.

Please use the statement 
```python
from src.values.py2noug import py2noug
```
at the top of the file to convert python values to Nougaro values.

Python types that can be converted into Nougaro values are: `str`, `int`, `float`, `list`, `tuple` (converted into list), `None`. Other types will return generic value `Value`, which you can't make anythting with...

Example:
```python
AMAZING_CONSTANT = py2noug(3)
ANOTHER_AMAZING_CONSTANT = py2noug("Hello world :)")
```

### Lib with functions
If you want functions in your lib, paste this code in your file (replace the generic names/texts with appropriate things):
```python
# IMPORTS
# nougaro modules imports
from lib_.lib_to_make_libs import *
# built-in python imports
# here put the useful python imports your module will need ;)

class YourModuleName(Module):
    """ YourModuleName Module """
    def __init__(self, function_name):
        super().__init__("your_module_name", function_name, "https://link_to_report_bugs.com (not required)")

    def copy(self):
        """Return a copy of self"""
        copy = YourModuleName(self.name)
        return self.set_context_and_pos_to_a_copy(copy)
```

Then, to add a function, wait until I write the doc or copy other libs ;)

## `WHAT_TO_IMPORT` : DO NOT forget that one!!
When you have finished coding your amazing lib, create the `WHAT_TO_IMPORT` dict. It tells to the Nougaro Interpreter what should be imported and whit which name. Follow this syntax:
```python
WHAT_TO_IMPORT = {
    "name_of_a_constant": IDENTIFIER,
    "name_of_a_function": YourModuleName('function_name'),
}
```

## Here you go!
If you think that your lib is absolutly awesome, you can open a [PR](https://github.com/jd-develop/nougaro/pulls) to submit your idea. The best ideas will be implemented into vanilla Nougaro!
