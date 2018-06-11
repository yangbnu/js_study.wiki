Typical Modules will use return and return an Object to the Module, to which the methods bound to the Object will be accessible from the Module’s namespace.

## syntaxes

* ### Anonymous Object Literal return
```javascript
var Module = (function () {

  var privateMethod = function () {};
  var anotherMethod = function () {
           // public
         };
  
  return {
    publicMethodOne: function () {
       privateMethod() ;
    },
    publicMethodTwo: anotherMethod ,
    publicMethodThree: function () {

    }
  };

})();

```

* ### Locally scoped Object Literal

```javascript
var Module = (function () {

  // locally scoped Object
  var myObject = {};

  // declared with `var`, must be "private"
  var privateMethod = function () {};

  myObject.publiceMethod = function () {
    // take it away Mr. Public Method
  };
  
  return myObject;

})();
```

* ### extension Module
This part is about how to extend Module:
Let’s imagine it’s part of our application, but by design we’ve decided to not include something into the core of our application, so we could include it as a standalone Module, creating an extension.

Our Object for Module would look like:

```javascript
Object {someMethod: function, anotherMethod: function}
```
But what if I want to add our Module extension, so it ends up with another public method, maybe like this:

```javascript
Object {someMethod: function, anotherMethod: function, extension: function}
```
 Let’s create an aptly named ModuleTwo, and pass in our Module namespace, which gives us access to our Object to extend:

```javascript
var ModuleTwo = (function (Module) {
    
    Module.extension = function () {
        // another method!
    };
    
    return Module;
    
})(Module || {});


// Object {someMethod: function, anotherMethod: function, extension: function}
console.log(Module);

```
Module gets passed into ModuleTwo, an extension method is added and then returned again. 

* ###  Importing others into a Module

```javascript
// Global module
var myModule = (function ( jQ, _ ) {
  
    function privateMethod1(){
        jQ(".container").html("test");
    }

    function privateMethod2(){
      console.log( _.min([10, 5, 100, 2, 1000]) );
    }
    
    return{
        publicMethod: function(){
            privateMethod1();                
        }            
    };
   
// Pull in jQuery and Underscore
}( jQuery, _ ));

myModule.publicMethod();
```










***


e.g. 
1
```javascript
MYAPP.utilities.array = (function () {

        // private properties
    var array_string = "[object Array]",
        ops = Object.prototype.toString,

        // private methods
        inArray = function (haystack, needle) {
            for (var i = 0, max = haystack.length; i < max; i += 1) {
                if (haystack[i] === needle) {
                    return i;
                }
            }
            return −1;
        },
        isArray = function (a) {
            return ops.call(a) === array_string;
        };
        // end var

    // revealing public API
    return {
        isArray: isArray,
        indexOf: inArray
    };
}());
```

other

```javascript
var basketModule = (function () {

  // privates

  var basket = []; 

  function doSomethingPrivate() {
    //...
  }

  function doSomethingElsePrivate() {
    //...
  }

  // Return an object exposed to the public
  return { 

    // Add items to our basket
    addItem: function( values ) {
      basket.push(values);
    },

    // Get the count of items in the basket
    getItemCount: function () {
      return basket.length;
    },

    // Public alias to a  private function
    doSomething: doSomethingPrivate,

    // Get the total value of items in the basket
    getTotal: function () {

      var itemCount = this.getItemCount(),
          total = 0;

      while (itemCount--) {
        total += basket[itemCount].price;
      }

      return total;
    }
  };
}());

```




ref:
> http://www.adequatelygood.com/JavaScript-Module-Pattern-In-Depth.html

> https://toddmotto.com/mastering-the-module-pattern/

> https://addyosmani.com/resources/essentialjsdesignpatterns/book/

> Learning JavaScript Design Patterns



