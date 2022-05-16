# `statistics` module

The `statistics` module can be imported with the statement `import statistics`.

The `statistics` module is used to do statistics.

# Functions
* `mean(list)`: calculate the mean of a list of numbers. 
* `geometric_mean(list)`: calculate the geometric mean of a list of positive numbers.
* `harmonic_mean(list)`: calculate the harmonic mean of a list of positive numbers.
* `median(list)`: calculate the median of a list of numbers.
* `quantiles(list, n=4, method='exclusive')`: cut a list of numbers in `n` parts and returns a list of the values where the list was cut, using `exclusive` or `inclusive` method. `n` and `method` are optional.
* `scope(list)`: calculate the scope of a list of numbers: `max(list) - min(list)`.
* `mode(list)`: calculate the mode of a list of numbers, i.e. the most common value.
* `multimode(value)`: calculate the modes of a list or a str, i.e. the most common values. It returns a list.