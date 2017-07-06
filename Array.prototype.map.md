ref: https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/Array/map

# Syntax
```javascript
var new_array = arr.map(function callback(currentValue, index, array) {
    // Return element for new_array
}[, thisArg])
```
## Parameters

### callback
Function that produces an element of the new Array, taking three arguments:
 
### currentValue
The current element being processed in the array.
### index
The index of the current element being processed in the array.
### array
The array map was called upon.
### thisArg
Optional. Value to use as this when executing callback.
## Return value

A new array with each element being the result of the callback function.

# Examples
```javascript
var numbers = [1, 5, 10, 15];
var doubles = numbers.map(function(x) {
   return x * 2;
});
// doubles is now [2, 10, 20, 30]
// numbers is still [1, 5, 10, 15]
```


