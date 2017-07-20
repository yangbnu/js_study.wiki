## Namespace Pattern

* ### Why Namespace

It’s All About Organization.Namespaces help reduce the number of globals. Reducing Conflicts & Data Overwriting. Avoid naming collisions in your own code, and collisions between your code and third-party code on the same page, such as JavaScript libraries or widgets.


* ### General Purpose Namespace Function

```javascript
// create the root namespace and making sure we're not overwriting it
var MYAPPLICATION = MYAPPLICATION || {};
 
// create a general purpose namespace method
// this will allow us to create namespace a bit easier
MYAPPLICATION.createNS = function (namespace) {
    var nsparts = namespace.split(".");
    var parent = MYAPPLICATION;
 
    // we want to be able to include or exclude the root namespace 
    // So we strip it if it's in the namespace
    if (nsparts[0] === "MYAPPLICATION") {
        nsparts = nsparts.slice(1);
    }
 
    // loop through the parts and create 
    // a nested namespace if necessary
    for (var i = 0; i < nsparts.length; i++) {
        var partname = nsparts[i];
        // check if the current parent already has 
        // the namespace declared, if not create it
        if (typeof parent[partname] === "undefined") {
            parent[partname] = {};
        }
        // get a reference to the deepest element 
        // in the hierarchy so far
        parent = parent[partname];
    }
    // the parent is now completely constructed 
    // with empty namespaces and can be used.
    return parent;
};
 
// Create the namespace for products
MYAPPLICATION.createNS("MYAPPLICATION.MODEL.PRODUCTS");
 
MYAPPLICATION.MODEL.PRODUCTS.product = function(width, height){
    // private variables
    var dimensions = {
        width: width,
        height: height
    };
    // private methods
    // creating getWidth and getHeight
    // to prevent access by reference to dimensions
    var getWidth = function(){
        return dimensions.width;
    };
    var getHeight = function(){
        return dimensions.height;
    };
    // public API
    return {
        getWidth: getWidth,
        getHeight: getHeight
    };
};
 
// Create the namespace for the logic
MYAPPLICATION.createNS("MYAPPLICATION.LOGIC.BUSINESS");
 
 
MYAPPLICATION.LOGIC.BUSINESS.createAndAlertProduct = function () {
    var model = MYAPPLICATION.MODEL.PRODUCTS;
    var p = new model.product(50,100);
    alert(p.getWidth() + " " + p.getHeight());
};

```

* ### Declaring Dependencies

JavaScript libraries are often modular and namespaced, which enables you to include only the modules you require.
It’s a good idea to declare the modules your code relies on at the top of your function or module.

```javascript

var myFunction = function () {
    // dependencies
    var event = YAHOO.util.Event,
        dom = YAHOO.util.Dom;
 
    // use event and dom variables
    // for the rest of the function...
};

```


his is an extremely simple pattern, but at the same time it has numerous benefits:

1. Explicit declaration of dependencies signals to the users of your code the specific script files that they need to make sure are included in the page.
明确的声明依赖是告知你代码的用户，需要保证指定的脚本文件被包含在页面中。

2. Upfront declaration at the top of the function makes it easy to find and resolve dependencies.
将声明放在函数顶部使得依赖很容易被查找和解析。

3. Working with a local variable (such as dom) is always faster than working with a global (such as YAHOO) and even faster than working with nested properties of a global variable (such as YAHOO.util.Dom), resulting in better performance. When following this dependency declaration pattern, the global symbol resolution is performed only once in the function. After that the local variable is used, which is much faster.
本地变量（如dom）永远会比全局变量（如YAHOO）要快，甚至比全局变量的属性（如YAHOO.util.Dom）还要快，这样会有更好的性能。使用了依赖声明模式之后，全局变量的解析在函数中只会进行一次，在此之后将会使用更快的本地变量。

4. Smaller code after minification—most minification tools will rename local variables (so event will likely become just one character such as A) but willl not rename global variables, because it’s usually not safe to do so. (Google Closure compiler in “advanced” mode is an exception, but even then you have to be careful.)
一些高级的代码压缩工具比如YUI Compressor和Google Closure compiler会重命名本地变量（比如event可能会被压缩成一个字母，如A），这会使代码更精简，但这个操作不会对全局变量进行，因为这样做不安全


ref:
1. http://mikecavaliere.com/your-js-is-a-mess-javascript-namespacing/
































