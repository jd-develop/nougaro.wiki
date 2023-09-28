# `random` module

The `random` module can be imported with the statement `import random`.

The `random` module is used to generate random numbers.

## Functions
* `random.randint(a, b)`: generate a random integer between `a` and `b`. `a` and `b` must be integers. Condition `a <= b` MUST be verified.
* `random.random()`: generate a random floating number between 0.0000000000000000 and 1.0000000000000000.
* `random.choice(list)`: return a random element of the `list`.
* `random.shuffle(list)`: shuffles and returns `list`.
* `random.seed(int)`: set the seed to generate numbers to `int`.