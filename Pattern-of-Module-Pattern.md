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
So far our Object for Module would look like:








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



