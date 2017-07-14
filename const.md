Constants are block-scoped, much like variables defined using the let statement. The value of a constant cannot change through re-assignment, and it can't be redeclared.

## Syntax
> const name1 = value1 [, name2 = value2 [, ... [, nameN = valueN]]];

## Description
This declaration creates a constant whose scope can be either global (on the window object) or local to the block in which it is declared. 


## Examples

* An initializer for a constant is required; that is, you must specify its value in the same statement in which it's declared (which makes sense, given that it can't be changed later).

```javascript
// define MY_FAV as a constant and give it the value 7
const MY_FAV = 7;

// this will throw an error,it can't be changed later
MY_FAV = 20;

// trying to redeclare a constant throws an error
const MY_FAV = 20;

// this throws an error too. the name MY_FAV is reserved for constant above.
var MY_FAV = 20;

// this throws an error too.
let MY_FAV = 20;

// throws an error, missing initializer in const declaration
const FOO; 

``` 

* The const declaration creates a read-only reference to a value. It does not mean the value it holds is immutable, just that the variable identifier cannot be reassigned.

```javascript

// define MY_FAV as a constant and give it the value 7
const MY_FAV = 7;

// it's important to note the nature of block scoping
if (MY_FAV === 7) { 
    // this is fine and creates a block scoped MY_FAV variable 
    // (works equally well with let to declare a block scoped non const variable)
    let MY_FAV = 20;

    // MY_FAV is now 20
    console.log('my favorite number is ' + MY_FAV);

    // throws an error, this gets hoisted into the global context
    var MY_FAV = 20;
}

// MY_FAV is still 7
console.log('my favorite number is ' + MY_FAV);

```

* where the content is an object, this means the object's contents (e.g. its parameters) can be altered.

```javascript
// const also works on objects
const MY_OBJECT = {'key': 'value'};

// Attempting to overwrite the object throws an error
MY_OBJECT = {'OTHER_KEY': 'value'};

// However, object keys are not protected,
// so the following statement is executed without problem
MY_OBJECT.key = 'otherValue'; // Use Object.freeze() to make object immutable


// The same applies to arrays
const MY_ARRAY = [];
// It's possible to push items into the array
MY_ARRAY.push('A'); // ["A"]
// However, assigning a new array to the variable throws an error
MY_ARRAY = ['B']


```




