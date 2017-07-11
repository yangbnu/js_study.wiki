## 1.two special features of the functions

* They are objects.
* They provide local scope.

> functions provide scope. In JavaScript there’s no curly braces local scope; in other words, blocks don’t create scope. There’s only function scope. Any variable defined with var inside of a function is a local variable, invisible outside the function. Saying that curly braces {} don’t provide local scope means that if you define a variable with var inside of an if condition or inside of a for or a while loop, that doesn’t mean the variable is local to that if or for. It’s only local to the wrapping function, and if there’s no wrapping function, it becomes a global variable. Minimizing the number of globals is a good habit, so functions are indispensable when it comes to keeping the variable scope under control.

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













