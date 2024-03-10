# Statements
## List
There is the list of test statements in Nougaro :

| Nougaro   | Python    |
|-----------|-----------|
| if        | if        |
| then      | :         |
| elif      | elif      |
| else      | else      |

## Usage

`if <cond> then <expr> (elif <cond> then <expr>)(else <expr>)`
(`(word)` : optional)

Multi-line :
```
if <cond> then
    <some code here>
end
```

```
if <cond> then
    <some code here>
else
    <some other code>
end
```
etc.

# Test operators
They are exactly same as Python ones :
| Nougaro   | Python    | Comments                        |
|-----------|-----------|---------------------------------|
| ==        | ==        | equals to                       |
| !=        | !=        | different than                  |
| <         | <         | less than                       |
| <=        | <=        | less than or equals             |
| \>        | \>        | greater than                    |
| \>=       | \>=       | greater than or equals          |
| in        | in        | check if a value is in another  |

Note that the `in` keyword can check if :
* `int`, `float`, `str`, `list` or `NoneValue` is in another `str`
* any value is in a `list`

# Logical operators
There is one logical operator that isn't here in Python. There is a list :
| Nougaro   | Python    | Comments                        |
|-----------|-----------|---------------------------------|
| and       | and       | boolean 'and'                   |
| or        | or        | boolean 'or'                    |
| xor       | ^         | boolean 'exclusive or'          |
| not       | not       | boolean 'not' (inverter)        |

# Logicals constants
| Nougaro   | Python    | Comments                        |
|-----------|-----------|---------------------------------|
| True      | True      | equals to 1                     |
| False     | False     | equals to 0                     |

# Examples

* `if foo == bar then var foo = 12`
* `if bar != foo then var foo = 12 else var bar = 13`
*
```
if foo > bar and 12 <= variable then
    var bar = variable
elif foo < bar xor foo > variable then
    var foo = 3
end
```
*
```
if foo > bar and 12 <= variable then
    var bar = variable
elif foo < bar xor foo > variable then
    var foo = 3
else
    var foo = 12
end
```
