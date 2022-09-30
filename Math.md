# `math` module

The `math` module can be imported with the statement `import math`.

The `math` module is used to do math. To do statistics, use the [`statistics`](https://github.com/jd-develop/nougaro/wiki/Statistics) module.

# Functions
* `math_sqrt(number)` : calculates the square root of a number n. _n ∈ **R+**_
* `math_root(number, k)` : calculates the k root of a number n. _n ∈ **R+**, k ∈ **R**_
* `math_degrees(angle)` : transform a radian angle to a degree angle. _angle ∈ **R**_
* `math_radians(angle)` : transform a degree angle to a radian angle. _angle ∈ **R**_
* `math_sin(angle)` : calculates sine of an angle in radians. _angle ∈ **R**_
* `math_cos(angle)` : calculates cosine of an angle in radians. _angle ∈ **R**_
* `math_tan(angle)` : calculates tangent of an angle in radians. _angle ∈ **R**_
* `math_asin(sin)` : calculates arcsine of an sin (result in radians). _sin ∈ [-1, 1]_
* `math_acos(cos)` : calculates arccosine of an cos (result in radians). _cos ∈ [-1, 1]_
* `math_atan(tan)` : calculates arctangent of an tan (result in radians). _tan ∈ **R**_
* `math_abs(number)` : calculates absolute value of number. _n ∈ **R**_
* `math_log(number, base)` : calculates natural logarithm of a number if no base given, or logarithm of a number in the given baser. _n, base ∈ **R**_
* `math_log2(number)`: same as `math_log(number, 2)`. _n ∈ **R**_

# Constants
* `math_pi` : [Pi](https://en.wikipedia.org/wiki/Pi). _3.141592653589793_
* `math_sqrt_pi` : square root of pi (`sqrt(math_pi)`). _1.7724538509055159_
* `math_e` : [Euler's number](https://en.wikipedia.org/wiki/E_(mathematical_constant)). _2.718281828459045_