* ref
> https://developer.mozilla.org/en/docs/Web/JavaScript/Closures

* definition
> A closure is the combination of a function and the lexical environment within which that function was declared.

* explanation 
 
```javascript
function makeFunc() {
  var name = 'Mozilla';
  function displayName() {
    alert(name);
  }
  return displayName;
}

var myFunc = makeFunc();
myFunc();
```
> The above code has a closure because the function displayName() { alert(name);  }  is declared inside another function, makeFunc() in this example. 

> A closure is the combination of a function and the lexical environment within which that function was declared. This environment consists of any local variables that were in-scope at the time that the closure was created. In this case, myFunc is a reference to the instance of the function displayName created when makeFunc is run. The instance of displayName maintains a reference to its lexical environment, within which the variable name exists. For this reason, when myFunc is invoked, the variable name remains available for use and "Mozilla" is passed to alert.


` In JavaScript, if you use the function keyword inside another function, you are creating a closure. `

`   In JavaScript, if you declare a function within another function, then the local variables can remain accessible after returning from the function you called. `

`   A closure in JavaScript is like keeping a copy of all the local variables, just as they were when a function exited. This behavior allows any function to have access to the scope in which it was created, indefinitely.`










