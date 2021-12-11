# Statements
## List
There is the list of statements in Nougaro :

| Nougaro   | Python    |
|-----------|-----------|
| if        | if        |
| then      | :         |
| elif      | elif      |
| else      | else      |

## Usage

`if <cond> then <expr> (elif <cond> then <expr>)(else <expr>)`
(`(word)` : optional)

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

# Logical operators
There is one logical operator that isn't here in Python. There is a list :
| Nougaro   | Python    | Comments                        |
|-----------|-----------|---------------------------------|
| and       | and       | logical 'and'                   |
| or        | or        | logical 'or'                    |
| exclor    | ^         | logical 'exclusive or'          |
| not       | not       | logical 'not' (inverter)        |

# Logicals constants
| Nougaro   | Python    | Comments                        |
|-----------|-----------|---------------------------------|
| True      | True      | equals to 1                     |
| False     | False     | equals to 0                     |

# Examples

* `if foo == bar then var foo = 12`
* `if bar != foo then var foo = 12 else var bar = 13`
* `if foo > bar and 12 <= variable then var bar = variable elif foo < bar exclor foo > variable then var foo = 3`
* `if foo > bar and 12 <= variable then var bar = variable elif foo < bar exclor foo > variable then var foo = 3 else var foo = 12`
