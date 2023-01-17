# `math` module

The `math` module can be imported with the statement `import math`.

The `math` module is used to do math. To do statistics, use the [`statistics`](https://github.com/jd-develop/nougaro/wiki/Statistics) module.

# Functions
* `math.sqrt(number)` : calculates the square root of a number n. _n ∈ **R+**_
* `math.root(number, k)` : calculates the k root of a number n. _n ∈ **R+**, k ∈ **R**_
* `math.degrees(angle)` : transform a radian angle to a degree angle. _angle ∈ **R**_
* `math.radians(angle)` : transform a degree angle to a radian angle. _angle ∈ **R**_
* `math.sin(angle)` : calculates sine of an angle in radians. _angle ∈ **R**_
* `math.cos(angle)` : calculates cosine of an angle in radians. _angle ∈ **R**_
* `math.tan(angle)` : calculates tangent of an angle in radians. _angle ∈ **R**_
* `math.asin(sin)` : calculates arcsine of an sin (result in radians). _sin ∈ [-1, 1]_
* `math.acos(cos)` : calculates arccosine of an cos (result in radians). _cos ∈ [-1, 1]_
* `math.atan(tan)` : calculates arctangent of an tan (result in radians). _tan ∈ **R**_
* `math.abs(number)` : calculates absolute value of number. _n ∈ **R**_
* `math.log(number, base)` : calculates natural logarithm of a number if no base given, or logarithm of a number in the given baser. _n, base ∈ **R**_
* `math.log2(number)`: same as `math.log(number, 2)`. _n ∈ **R**_

# Constants
* `math.pi` : [Pi](https://en.wikipedia.org/wiki/Pi). _3.141592653589793_
* `math.sqrt_pi` : square root of pi (`math.sqrt(math.pi)`). _1.7724538509055159_
* `math.e` : [Euler's number](https://en.wikipedia.org/wiki/E_(mathematical_constant)). _2.718281828459045_