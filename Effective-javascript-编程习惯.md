* Avoid declaring global variables. Declare variables as locally as possible.
尽量避免使用全局变量，尽可能使用局部变量

*   Always declare new local variables with var.
定义新的变量 记得用关键字 var, 否则该变量不是局部变量，而是全局变量了

* AVOID WITH
避免使用 with

```javascript
例子：
function status(info) {
    var widget = new Widget();
    with (widget) {
        setBackground("blue");
        setForeground("white");
        setText("Status: " + info); // ambiguous reference
        show();
    }
}

使用：
status("connecting"); // Status: connecting
Widget.prototype.info = "[[widget info]]";
status("connected");  // Status: [[widget info]]

正确的写法:

function status(info) {
    var w = new Widget();
    w.setBackground("blue");
    w.setForeground("white");
    w.addText("Status: " + info);
    w.show();
}
The behavior of this version is much more predictable. 
None of the variable references are sensitive to the contents of the object w. 

```

* UNDERSTAND VARIABLE HOISTING
理解变量定义上移

**Variable declarations within a block are implicitly hoisted to the top of their enclosing function.**
 
> JavaScript does not support block scoping: Variable definitions are not scoped to their nearest enclosing statement or block, but rather to their containing function.
> （JavaScript 不是块作用域，而是函数function 作用域）

```javascript
例子：

   function isWinner(player, others) {
        var highest = 0;
        for (var i = 0, n = others.length; i < n; i++) {
            var player = others[i];
            if (player.score > highest) {
                highest = player.score;
            }
        }
        console.log(  player.score );   // 3
        return player.score > highest;  // false
    }

    var player = {score : 2};
    var others = [{score : 1},{score : 3}];
    console.log(isWinner(player,others));

As a result, the return statement sees player as the last element of others 
instead of the function’s original player argument.
JavaScript variables are function-scoped rather than block-scoped

```

**A good way to think about the behavior of JavaScript variable declarations is to understand them as consisting of two parts: a declaration and an assignment. JavaScript implicitly “hoists” the declaration part to the top of the enclosing function and leaves the assignment in place. In other words, the variable is in scope for the entire function, but it is only assigned at the point where the var statement appears.**

var hoisting example:
```javascript
function f() {

   // ...
   // ...
   {
      // ...
      var x = /* ... */;
      // ...       
   }
   // ...

} 

等价于：

function f() {
   var x = /* ... */;
   // ...
   // ...
   {
      // ...
      x = /* ... */;
      // ...       
   }
   // ...

} 

```

The one exception to JavaScript’s lack of block scoping is, appropriately enough, exceptions. That is, try...catch binds a caught exception to a variable that is scoped just to the catch block:
有一种情况例外：那就是 try catch . catch 里面的变量只在catch block里，不是 function 里，例如：

```javascript
        function test() {
            var x = "var", result = [];  // x = "var" , 在Local 作用域里
            result.push(x);
            try {
                throw "exception";
            } catch (x) {     // x = "exception" 在 catch 作用域里 
                x = "catch";
            }
            result.push(x);    // x = "var" , 在Local 作用域里
            return result;
        }
        test(); // ["var", "var"]


```


* USE IMMEDIATELY INVOKED FUNCTION EXPRESSIONS TO CREATE LOCAL SCOPES

在局部环境里定义局部变量


```javascript
function wrapElements(a) {
    var result = [];  //-> 这里定义了var result = [], i, n; 并且在作用域 function wrapElements 给这三个变量分配空间
    for (var i = 0, n = a.length; i < n; i++) {
        result[i] = function() { 
                                return a[i]; //-> 这里是使用引用变量 i, 这里只存储了i的地址不是值
                                };
    }
    return result;
}

var wrapped = wrapElements([10, 20, 30, 40, 50]);
var f = wrapped[0];
f(); // undefined

``` 

The way to make sense of this example is to understand the distinction between binding and assignment. Entering a scope at runtime allocates a “slot” in memory for each variable binding in that scope. The wrapElements function binds three local variables: result, i, and n. So when it is called, wrapElements allocates slots for these three variables. On each iteration of the loop, the loop body allocates a closure for the nested function. The bug in the program comes from the fact that the programmer apparently expected the function to store the value of i at the time the nested function was created. But in fact, it contains a reference to i. Since the value of i changes after each function is created, the inner functions end up seeing the final value of i. This is the key point about closures:

**Closures store their outer variables by reference, not by value.**

So all the closures created by wrapElements refer to the single shared slot for i that was created before the loop. Since each iteration of the loop increments i until it runs off the end of the array, by the time we actually call one of the closures, it looks up index 5 of the array and returns undefined.

The solution is to force the creation of a local scope by creating a nested function and calling it right away:

```javascript

function wrapElements(a) {
    var result = [];
    for (var i = 0, n = a.length; i < n; i++) {
       (function() {
           var j = i;
           result[i] = function() { return a[j]; };// 局部定义变量 j
       })();
    }
    return result;
}

或者

function wrapElements(a) {
    var result = [];
    for (var i = 0, n = a.length; i < n; i++) {
       (function(j) {
           result[i] = function() { return a[j]; }; // 局部定义变量 j
       })(i);
    }
    return result;
}


```



