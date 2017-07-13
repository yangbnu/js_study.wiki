### Description
The arguments object is an Array-like object corresponding to the arguments passed to a function.

> The arguments object is a local variable available within all functions. You can refer to a function's arguments within the function by using the arguments object. This object contains an entry for each argument passed to the function, the first entry's index starting at 0.

### get

For example, if a function is passed three arguments, you can refer to them as follows:
```JavaScript 
arguments[0]
arguments[1]
arguments[2]
```

### set
The arguments can also be set:
```JavaScript
arguments[1] = 'new value';
```

The arguments object is not an Array. It is similar to an Array, but does not have any Array properties except length. For example, it does not have the pop method. However it can be converted to a real Array:
```JavaScript
var args = Array.prototype.slice.call(arguments);
```
在JavaScript中arguments不是一个真的数组。从Array.prototype中借用slice()方法帮助我们将arguments转换成数组，以便能更好地对它进行操作。
```JavaScript
    var testFn = function(x,y,z){
       var myArray = [6,7,8,9,10];
        console.log(testFn.arguments);  // [1, 2, 3, 4, 5, callee: function, Symbol(Symbol.iterator): function]
        console.log(typeof testFn.arguments);  // object
        console.log(Array.prototype.slice.call(testFn.arguments)); // [[1, 2, 3, 4, 5]]
        console.log(testFn.arguments.slice());  // Uncaught TypeError: testFn.arguments.slice is not a function
        console.log(myArray.slice()); // [6, 7, 8, 9, 10]
    } 
    testFn(1,2,3,4,5);
```










