.apply

we pass two parameters to apply: 
* (1) the object to be used as the function context, and 
* (2) an array of values to be used as the invocation arguments. 

***
.call

The call method is used in a similar manner, except that the arguments are passed directly in the argument list rather than as an array.


## 1. Function.prototype.apply

### Syntax
> function.apply(thisArg, [argsArray])

**thisArg**: The object that will serve as the function **context**

**[argsArray]**: the argument to apply is an array of items that will be used as function **arguments** 

### Examples

```javascript
var nextStep = function (order) {
     if(order == 'open')
     {
        this.status = 'upcoming';
     }
     else if(this.status == 'upcoming')
     {
        this.status = 'current';
     }
     else if(this.status == 'current')
     {
        this.status = 'Completed';
     }

     console.log(this.name +" : " + this.status);
};

var job1 ={ name : 'A', status : 'current'};
var job2 ={ name : 'B', status : 'upcoming'};
nextStep.apply(job1,['open']); //A : upcoming
nextStep.apply(job2,[void 0]); //B : current
nextStep.apply(job2,[void 0]); //B : Completed
```


## 2. Function.prototype.call

### Syntax
> function.call(thisArg, arg1, arg2, ...)

### Examples

```javascript
function Product(name, price) {
  this.name = name;
  this.price = price;
}

function Food(name, price) {
  Product.call(this, name, price);
  this.category = 'food';
}

function Toy(name, price) {
  Product.call(this, name, price);
  this.category = 'toy';
}

var cheese = new Food('feta', 5);
var fun = new Toy('robot', 40);
```

**the diff of apply & call**

 When you have a function that takes only one parameter, you can save the work of creating arrays with just one element:

```javascript
var sayHi = function (who) {
    return "Hello" + (who ? ", " + who : "") + "!";
};

var alien = {};

sayHi.apply(alien, ["humans"]); // "Hello, humans!"
sayHi.call(alien, "humans"); // "Hello, humans!"

```



























