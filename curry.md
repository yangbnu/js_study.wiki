##  Description

> currying is the technique of translating the evaluation of a function that takes **multiple arguments** (or a tuple of arguments) into evaluating a sequence of functions, each with **a single argument**. (每个函数只有一个输入参数)


> Currying is a transformation process—we transform a function.

## When to Use Currying

When you find yourself calling the same function and passing mostly the same parameters, then the function is probably a good candidate for currying. You can create a new function dynamically by partially applying a set of arguments to your function. The new function will keep the repeated parameters stored (so you don’t have to pass them every time) and will use them to pre-fill the full list of arguments that the original function expects.
(个人理解: 减少参数，提高函数重用性)

## application

**simple curry definition:**

```javascript
var curry =function(fn) {
        var slice = Array.prototype.slice,
            stored_args = slice.call(arguments, 1);       
        return function () {
            var new_args = slice.call(arguments),
                args = stored_args.concat(new_args);              
            return fn.apply(null, args);
        };
    }
```

* log util

```javascript
const logError = curry(function (prefix, text) {
    console.log(prefix, text);
}, 'Error : ');

const logSuccess = currier_v2(function (prefix, text) {
    console.log(prefix, text);
}, 'success : ' );

logError('this is err info '); //Error :  this is err info 
logSuccess('this is success info'); //success :  this is success info
```

*  ajax calls util

```javascript
const apiCall = function (url, method, body) {
  let json = JSON.stringify(body);
  const request = {
    body: json,
    credentials: 'same-origin',
    headers: {
      'Accept': 'application/json',
      'Content-Type': 'application/json',
    },
    method,
  };

  var deferred = $.Deferred();
  deferred.resolve("response words");

  return deferred;
}; // apiCall

const moviesApi = curry(apiCall,'/movies'); 

const createMovie = curry(moviesApi,'post'); 

const updateMovie = curry(moviesApi,'put'); 

var resultCreateMovie = createMovie({ title: 'The Matrix' });
 
 resultCreateMovie.then(function(responeseData){
   console.log("response data = " + responeseData); //  response data = response words
 });
 
updateMovie({ title: 'The Matrix', id: 1, rating: 5 });


```
ref:
https://templecoding.com/blog/2016/04/13/functional-javascript-introduction-and-currying/





















