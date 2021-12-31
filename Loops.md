# Loops
## List
| Nougaro   | Python    |
|-----------|-----------|
| while     | while     |
| for       | for       |
## Usage
* `while <cond> then <expr>`
* `for <identifier> = <start value> to <end value> (step <step>) then <expr>`
* `for <identifier> in <list> then <expr>`

IMPORTANT NOTE : start value CAN BE LESS THAN end value!! In this case, don't forget to give a negative step.

* It returns a [list](https://github.com/jd-develop/nougaro/wiki/Lists) of the values of `<expr>` after `then`. To get the last value, just divide the entire loop by -1.

# Examples

* `while foo == bar or variable <= foo then var foo = foo + 1`
* `for foo = 10 to 20 then var bar = bar + foo + variable/3`
* `for foo = -10 to 0 step 2 then var bar = bar + variable*2`
* `for foo = 10 to -23 step -4 then var variable = bar + foo^3`
* `for foo in [3, 2, "string", bar](1, 2, -1) then foo+bar`