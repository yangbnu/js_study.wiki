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

Closures actually store references to their outer variables, rather than copying their values. 

* Practical closures

Emulating private methods with closures:
> Languages such as Java provide the ability to declare methods private, meaning that they can only be called by other methods in the same class.

> JavaScript does not provide a native way of doing this, but it is possible to emulate private methods using closures. Private methods aren't just useful for restricting access to code: they also provide a powerful way of managing your global namespace, keeping non-essential methods from cluttering up the public interface to your code.

> The following code illustrates how to use closures to define public functions that can access private functions and variables. Using closures in this way is known as the module pattern:

```javascript
var makeCounter = function() {
  var privateCounter = 0;
  function changeBy(val) {
    privateCounter += val;
  }
  return {
    increment: function() {
      changeBy(1);
    },
    decrement: function() {
      changeBy(-1);
    },
    value: function() {
      return privateCounter;
    }
  }  
};

var counter1 = makeCounter();
var counter2 = makeCounter();
alert(counter1.value()); /* Alerts 0 */
counter1.increment();
counter1.increment();
alert(counter1.value()); /* Alerts 2 */
counter1.decrement();
alert(counter1.value()); /* Alerts 1 */
alert(counter2.value()); /* Alerts 0 */
```

The shared lexical environment is created in the body of an anonymous function, which is executed as soon as it has been defined. The lexical environment contains two private items: a variable called privateCounter and a function called changeBy. Neither of these private items can be accessed directly from outside the anonymous function. Instead, they must be accessed by the three public functions that are returned from the anonymous wrapper.

Notice how each of the two counters, counter1 and counter2, maintains its independence from the other. Each closure references a different version of the privateCounter variable through its own closure. Each time one of the counters is called, its lexical environment changes by changing the value of this variable; however changes to the variable value in one closure do not affect the value in the other closure.


* Creating closures in loops: A common mistake

Consider the following example:

```javascript
         self.test02 = function (){
            console.log("Countdown:");
            for(var i=5; i>=0; i--) {     // i is now block-scoped
               setTimeout(function() {
                  console.log(i===0 ? "GO!" : i);
               }, (i*500));
            } // end for
         }
         self.test02(); // -1  -1  -1  -1  -1  -1 
```

If you try this code out, you'll see that it doesn't work as expected.


> The reason for this is that the anonymous function() { console.log(i===0 ? "GO!" : i); } are closures; they consist of the function definition and the captured environment from the self.test02  function's scope. Six closures have been created by the loop, but each one shares the same single lexical environment, which has a variable i. The value of i is determined when the anonymous function are executed. Because the loop has already run its course by that time, the i variable  (shared by all six closures) has been left pointing to the last.


One solution  _use more closures_

```javascript
        self.test03 = function() {
            var countFun = function(data) {
                return function() {
                    console.log(data === 0 ? "GO!" : data);
                }
            }
            console.log("Countdown:");
            for (var i = 5; i >= 0; i--) { // i is now block-scoped
                setTimeout(countFun(i), (i * 500));
            } // end for
        }
        self.test03(); // Go 1 2 3 4 5
```

One other solution  using anonymous closures

```javascript

        self.test04 = function (){
            console.log("Countdown:");
            for(var i=5; i>=0; i--) {     // i is now block-scoped
              (function(){
                var k = i;
                setTimeout(function() {
                   console.log(k===0 ? "GO!" : k);
                }  , (i*500));
              })()

            } // end for
        }
        self.test04(); // Go 1 2 3 4 5

```

* The [[scope]] property

When a given execution context encounters a function definition in the code, a new function object is created with an internal property named [[scope]] (as in lexical scope) which references the current VariableEnvironment. (ES 5 13.0-2)

Every function gets a [[scope]] property, and when the function is invoked the value of the scope property is assigned to the outer lexical environment reference (or outerLex) property of its VariableEnvironment. (ES 5 10.4.3.5-7) In this way, each VariableEnvironment inherits from the VariableEnvironment of its lexical parent. This scope chaining runs the length of the lexical hierarchy starting from the global object.

Let’s see how our pseudo-code looks now:

 ```javascript
//VariableEnvironment: {x: undefined, etc.};
var x = "global";
//VariableEnvironment: {x: "global", etc.};
 
function outer() {
    //VariableEnvironment: {y: undefined, outerLex: {x: "global", etc.}};
    var y = "outer";    
    //VariableEnvironment: {y: "outer", outerLex: {x: "global", etc.}};
 
    function inner() {
        //VariableEnvironment: {x: undefined, outerLex: {y: "outer", outerLex: {x:"global", etc.}};
        var x = "inner";    
        //VariableEnvironment: {x: "inner", outerLex: {y: "outer", outerLex: {x:"global", etc.}};
    }
}
``` 
> The [[scope]] property acts as a bridge between nested VariableEnvironments and enables the process by which outer variables are embedded by inner VariableEnvironments (and prioritized by lexical proximity). The [[scope]] property also enables closures, since without it the variables of an outer function would be dereferenced and garbage collected once the outer function returned.

ref:
https://javascriptweblog.wordpress.com/2010/10/25/understanding-javascript-closures/

