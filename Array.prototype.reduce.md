The reduce() method applies a function against an accumulator and each element in the array (from left to right) to reduce it to a single value.

That's it. You just reduced the "numbers" collection into the "total" variable.

# Syntax
> arr.reduce(callback[, initialValue])

# Example
``
var sum = [1, 2, 3].reduce(
  function(total, num){ return total + num }
  , 0);
``