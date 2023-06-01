# List of built-in variables

## Nougaro informations
* `__noug_version__`: string of the Nougaro version (e.g. "alpha 0.10".)
* `__python_version__`: string of the Python version (e.g. "3.10.5")
* `__noug_dir__`: string of the absolute path of the directory where shell.(py/exe) is located. May be used with file I/O `read` and `write` statements

## OS informations
* `__os_name__` : name of the Operating System (e.g. "Windows", "Linux", "Darwin" -for MacOS-, "Java" -for Jython-...)
* `__os_release__` : release of the OS (e.g. "10" for Windows 10, "Vista" for Windows Vista.)
* `__os_version__` : version of the OS (e.g. "10.0.19044" for Windows 10 build 19044.)

## Technical information
* `__symbol_table__` : string of the internal "p-formated" symbols dict. (doesn't work, will be fixed soon)

# Examples
```
print("You use nougaro version " + __noug_version__ + ", interpreted with Python " + __python_version__)
print("You use " + __os_name__ + " " + __os_release__ + " " + __os_version__)
```
On the Jean Dubois' computer, under Windows 10 21H2, it returns :
```
You use nougaro version alpha 0.8.1, interpreted with Python 3.10.5
You use Windows 10 10.0.19044
```

Note that this code is in [examples.noug](https://github.com/jd-develop/nougaro/blob/main/example.noug)
