# List of built-in variables

## Nougaro informations
* `noug_version` : this is the string of the Nougaro version (e.g. "alpha 0.2".)

## OS informations
* `os_name` : name of the Operating System (e.g. "Windows", "Linux", "Darwin" -for MacOS-, "Java" -for Jython-...)
* `os_release` : release of the OS (e.g. "10" for Windows 10, "Vista" for Windows Vista.)
* `os_version` : version of the OS (e.g. "10.0.19044" for Windows 10 build 10.0.19044.)

# Examples
```
print("You use nougaro version " + noug_version)
print("You use " + os_name + " " + os_release + " " + os_version)
```
On the Jean Dubois' computer, under Windows 10 21H2, it returns :
```
You use nougaro version alpha 0.2
You use Windows 10 10.0.19044
```

Note that this code is in [examples.noug](https://github.com/jd-develop/nougaro/blob/main/example.noug)
