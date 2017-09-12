
# property

* get
A function which serves as a getter for the property, or undefined if there is no getter. The function return will be used as the value of the property.
Defaults to undefined.

* set
A function which serves as a setter for the property, or undefined if there is no setter. The function will receive as only argument the new value being assigned to the property.
Defaults to undefined.

* value
The value associated with the property. Can be any valid JavaScript value (number, object, function, etc).
Defaults to undefined.

# Description

This method allows a precise addition to or modification of a property on an object. 
By default, values added using Object.defineProperty() are immutable.

* configurable
true if and only if the type of this property descriptor may be changed and if the property may be deleted from the corresponding object.
Defaults to false.

* enumerable
true if and only if this property shows up during enumeration of the properties on the corresponding object.
Defaults to false.
 
* writable
true if and only if the value associated with the property may be changed with an assignment operator.
Defaults to false.

 Altogether these various attributes make up a property descriptor. For example, a simple descriptor might look something like the following:

```javascript
{
  value: "test",
  writable: true,
  enumerable: true,
  configurable: true
}



```
 

Example Usage:

```javascript
var obj = {};
 
Object.defineProperty( obj, "value", {
  value: true,
  writable: false,
  enumerable: true,
  configurable: true
});


var obj = {};
 
Object.defineProperties(obj, {
  "value": {
    value: true,
    writable: false
  },
  "name": {
    value: "John",
    writable: false
  }
});
 

// Example of an object property added
// with defineProperty with an accessor property descriptor
var bValue = 38;
Object.defineProperty(o, 'b', {
  get: function() { return bValue; },
  set: function(newValue) { bValue = newValue; },
  enumerable: true,
  configurable: true
});
o.b; // 38

```

#  Object.keys( obj )

* Example Implementation:

```javascript

Object.keys = function( obj ) {
  var array = new Array();
  for ( var prop in obj ) {
    if ( obj.hasOwnProperty( prop ) ) {
      array.push( prop );
    }
  }
  return array;
};
```
* Example Usage:

```javascript
     var typeCity = { type :"city" };
     var city3 =  Object.create(typeCity,
      { 
         name :{ value : 'beijing',enumerable: true } 
      } );  

     var city4 =  Object.create(typeCity,
      { 
       name :{ value : 'wuhan' } 
      });

     console.log( Object.keys(typeCity)); //["type"] 
     console.log( Object.keys(city3));    //[ ]

``` 

