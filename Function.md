ref javascript patterns
## 1.two special features of the functions

* They are objects.
* They provide local scope.

> functions provide scope. In JavaScript there’s no curly braces local scope; in other words, blocks don’t create scope. There’s only function scope. Any variable defined with var inside of a function is a local variable, invisible outside the function. Saying that curly braces {} don’t provide local scope means that if you define a variable with var inside of an if condition or inside of a for or a while loop, that doesn’t mean the variable is local to that if or for. It’s only local to the wrapping function, and if there’s no wrapping function, it becomes a global variable. Minimizing the number of globals is a good habit, so functions are indispensable when it comes to keeping the variable scope under control.

 
1. 函数是一等对象，他们可以被作为值传递，也可以拥有属性和方法。
2. 函数拥有本地作用域，而大括号不产生块级作用域。另外需要注意的是，变量的声明会被提前到本地作用域顶部。


***
## 2.Immediate Functions

The immediate function pattern is a syntax that enables you to execute a function as soon as it is defined.

```javascript

(function () {
     // ...
}());

or

(function () {
    // ...
})();
 

```

**This pattern is useful because it provides a scope sandbox for your initialization code.**

Think about the following common scenario: Your code has to perform some setup tasks when the page loads, such as attaching event handlers, creating objects, and so on. **All this work needs to be done only once**, so there’s no reason to create a reusable named function. But the code also requires some temporary variables, which you won’t need after the initialization phase is complete. It would be a bad idea to create all those variables as globals. That’s why you need an immediate function— ** to wrap all your code in its local scope and not leak any variables in the global scope**:

```javascript
(function () {

    var days = ['Sun', 'Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat'],
        today = new Date(),
        msg = 'Today is ' + days[today.getDay()] + ', ' + today.getDate();

    alert(msg);

}()); // "Today is Fri, 13"
```
> 如果这段代码没有被包裹到立即执行函数中，那么变量days、today、msg都会是全局变量，
> 而这些变量仅仅是由因为初始化而遗留下来的垃圾，没有任何用处。

### 2.1 Parameters of an Immediate Function

You can pass arguments to immediate functions

```javascript
(function (who, when) {

    console.log("I met " + who + " on " + when);

}("Joe Black", new Date()));
```
### 2.2 Returned Values from Immediate Functions

immediate function can return values and these return values can be assigned to variables

```javascript
var result = (function () {
return 2 + 2;
}());

 instead of a primitive value, an immediate function can return any type of value, including another function:
var getResult = (function () {
    var res = 2 + 2;
    return function () {
        return res;
    };
}());
```

设想一下这样的场景：你需要定义一个对象的属性，这个属性在对象的生命周期中都不会改变，但是在定义之前，你需要做一点额外的工作来得到正确的值。这种情况下你就可以使用立即执行的函数来包裹那些额外的工作，然后将它的返回值作为对象属性的值。

Immediate functions can also be used when you define object properties. Imagine you need to define a property that will likely never change during the life of the object, but before you define it a bit of work needs to be performed to figure out the right value. You can use an immediate function to wrap that work and the returned value of the immediate function will become the value of the property. The following code shows an example:

```javascript
 var o = {
    message: (function () {
        var who = "me",
            what = "call";
        return what + " " + who;
    }()),
    getMsg: function () {
        return this.message;
    }
};
// usage
o.getMsg(); // "call me"
o.message;  // "call me"
```
### 2.3 Benefits and Usage

helps wrap an amount of work you want to do without leaving any global variables behind 
> 立即执行的函数应用很广泛。它可以帮助我们做一些不想留下全局变量的工作。所有定义的变量都只是立即执行的函数的本地变量，你完全不用担心临时变量会污染全局对象。
> All the variables you define will be local to the self-invoking functions and you don’t have to worry about polluting the global space with temporary variables.


enables you to wrap individual features into self-contained modules.
> 这种模式也可以让你包裹一些独立的特性到一个封闭的模块中
> Imagine your page is static and works fine without any JavaScript. Then, in the spirit of progressive enhancement, you add a piece of code that enhances the page somehow. You can wrap this code (you can also call it a “module” or a “feature”) into an immediate function and make sure the page works fine with and without it. Then you can add more enhancements, remove them, split-test them, allow the user to disable them, and so on.
> You can use the following template to define a piece of functionality; let’s call it module1:

```javascript
 // module1 defined in module1.js
(function () {

  // all the module 1 code ...

}());
```


## 3. Immediate Object Initialization (立即初始化的对象)
Another way to protect from global scope pollution, similar to the immediate functions pattern previously described, is the following immediate object initialization pattern. This pattern uses an object with an init() method, which is executed immediately after the object is created. The init() function takes care of all initialization tasks.

Here’s an example of the immediate object pattern:
```javascript
({
    // here you can define setting values
    // a.k.a. configuration constants
    max_width: 600,
    max_height: 400,

    // you can also define utility methods
    gimmeMax: function () {
        return this.max_width + "x" + this.max_height;
    },

    // initialize
    init: function () {
        console.log(this.gimmeMax());
        // more init tasks...
    }
}).init();
```

You can also wrap the object and the init() invocation into grouping parentheses instead of wrapping the object only. In other words, both of these work:

```javascript
({...}).init();
({...}.init());
```

**Benefits**

> protect the global namespace while performing the one-off initialization tasks. It may look a little more involved in terms of syntax compared to just wrapping a bunch of code in an anonymous function, but if your initialization tasks are more complicated (as they often are) it adds structure to the whole initialization procedure. For example, private helper functions are clearly distinguishable because they are properties of the temporary object, whereas in an immediate function pattern, they are likely to be just functions scattered around.

> 这种模式的好处和自动执行的函数模式是一样的：在做一些一次性的初始化工作的时候保护全局作用域不被污染。从语法上看，这种模式似乎比只包含一段代码在一个匿名函数中要复杂一些，但是如果你的初始化工作比较复杂（这种情况很常见），它会给整个初始化工作一个比较清晰的结构。比如，一些私有的辅助性函数可以被很轻易地看出来，因为它们是这个临时对象的属性，但是如果是在立即执行的函数模式中，它们很可能只是一些散落的函数。

**NOTE**
> This pattern is mainly suitable for one-off tasks, and there’s no access to the object after the init() has completed. If you want to keep a reference to the object after it is done, you can easily achieve this by adding return this; at the end of init().
> 如果希望在这些工作完成后保持对对象的引用，只需要简单地在init()的末尾加上return this;即可。

## 4. Init-Time Branching (条件初始化)
> Init-time branching (also called load-time branching) is an optimization pattern. When you know that a certain condition will not change throughout the life of the program, it makes sense to test the condition only once. Browser sniffing (or feature detection) is a typical example.
> 条件初始化（也叫条件加载）是一种优化模式。当你知道某种条件在整个程序生命周期中都不会变化的时候，那么对这个条件的探测只做一次就很有意义。浏览器检测（或者条件检测）是一个典型的例子。

```javascript
// BEFORE ： inefficient （这段代码的问题就是效率不高）
var utils = {
    addListener: function (el, type, fn) {
        if (window.addEventListener) {
            el.addEventListener(type, fn, false);
        } else if (document.attachEvent) { // IE
            el.attachEvent('on' + type, fn);
        } else { // older browsers
            el['on' + type] = fn;
        }
    },
    removeListener: function (el, type, fn) {
        // pretty much the same...
    }
};
```
> The problem with this code is that it’s a bit inefficient. Every time you call utils.addListener() or utils.removeListener(), the same checks get executed over and over again.

```javascript
// AFTER

// the interface
var utils = {
    addListener: null,
    removeListener: null
};

// the implementation
if (window.addEventListener) {
    utils.addListener = function (el, type, fn) {
        el.addEventListener(type, fn, false);
    };
    utils.removeListener = function (el, type, fn) {
        el.removeEventListener(type, fn, false);
    };
} else if (document.attachEvent) { // IE
    utils.addListener = function (el, type, fn) {
        el.attachEvent('on' + type, fn);
    };
    utils.removeListener = function (el, type, fn) {
        el.detachEvent('on' + type, fn);
    };
} else { // older browsers
    utils.addListener = function (el, type, fn) {
        el['on' + type] = fn;
    };
    utils.removeListener = function (el, type, fn) {
        el['on' + type] = null;
    };
}

```
> The best strategy is to sniff features separately and then use load-time branching to do the sniffing only once.
> 最好的策略就是分别探测每个特性，然后使用条件初始化，使这种探测只做一次。

## 5. A Memoization Pattern

> Functions are objects, so they can have properties. In fact, they do have properties and methods out-of-the-box.

> 函数也是对象，所以它们可以有属性。事实上，函数也确实本来就有一些属性。

> You can add custom properties to your functions at any time. One use case for custom properties is to cache the results (the return value) of a function, so the next time the function is called, it doesn’t have to redo potentially heavy computations. Caching the results of a function is also known as memoization.

> 任何时候都可以给函数添加自定义属性。添加自定义属性的一个有用场景是缓存函数的执行结果（返回值），这样下次同样的函数被调用的时候就不需要再做一次那些可能很复杂的计算。缓存一个函数的运行结果也就是为大家所熟知的Memoization。

```javascript
var myFunc = function () {
var cachekey = JSON.stringify(myFunc.arguments),
result;
if (!myFunc.cache[cachekey]) {
result = {};
// ... expensive operation ...
myFunc.cache[cachekey] = result;
}
return myFunc.cache[cachekey];
};
// cache storage
myFunc.cache = {};
```
## 6. Configuration Objects
reduce the parameters  of functions.

```javascript

// BEFORE ： the signature of this function is already getting a little longer.
// be careful not to mix the order of the parameters
addPerson("Bruce", "Wayne", new Date(), null, null, "batman");

 Then the user of the function can do:

// AFTER : Easier to read and maintain 
 var conf = {
    username: "batman",
    first: "Bruce",
    last: "Wayne"
};
addPerson(conf);
```
