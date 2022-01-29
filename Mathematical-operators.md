# Operators

Here are the mathematical operators avaible in Nougaro (ordored by priority) :

| Nougaro   | Python    | Comments                        |
|-----------|-----------|---------------------------------|
| ^         | **        | power                           |
| *         | *         | multiplication                  |
| %         | %         | modulo                          |
| /         | /         | division                        |
| //        | //        | floor division                  |
| +         | +         | addition                        |
| -         | -         | substraction                    |
| \| \|     | abs()     | absolute value                  |

It respects operation priority and you can use parenthesis.

# Examples

* `3 * 4` returns 12
* `4 / 2` returns 2
* `1 + 1` returns 2
* `3 - 4` returns -1
* `10 % 7` returns 3
* `10 % 3` returns 1
* `10 // 7` returns 1
* `10 // 3` returns 3
* `5 ^ 2` returns 25
* `|-17|` returns 17
* `|23|` returns 23

* `|3 - 4*5|` returns 17
* `5 + 5 * 3 + 2` returns 22
* `(5 + 5) * (3 + 2)` returns 50