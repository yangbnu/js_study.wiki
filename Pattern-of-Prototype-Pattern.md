# benefits

the pattern an easy way to implement inheritance, but it can come with a performance boost as well: when defining functions in an object, they’re all created by reference (so all child objects point to the same function), instead of creating their own individual copies.

# requires 

> Object.create( prototype, optionalDescriptorObjects )

Object.create creates an object that has a specified prototype and optionally contains specified properties as well


# Using 
```javascript
var Car = {
    init: function(make, model, year) {
        this.make   = make;
        this.model  = model;
        this.year   = year;        
    },
    sayCar: function() {
        alert('I have a ' + this.year + ' ' + this.make + ' ' + this.model + '.');    
    }
};

// create 2 car objects for John and Jane
var johnCar = Object.create(Car),
    janeCar = Object.create(Car);

// call init method on John and Jane
johnCar.init('Ford', 'F150', '2011');
janeCar.init('Audi', 'A4', '2007');

// call method on Jane's car
janeCar.sayCar();

console.log(johnCar);
```

output
```javascript
 //console.log(johnCar); 

 {
 make: "Ford", model: "F150", year: "2011",
 __proto__: {init:ƒ (make, model, year),sayCar:ƒ ()}
 }
``` 

others usage

```
    var typeCity = { type :"city" };
    var city3 =  Object.create(typeCity,{ name :{ value : 'beijing',enumerable: true } });
    console.log( city3.__proto__ === typeCity ); // true

    var city4 =  Object.create(typeCity,{ name :{ value : 'wuhan' } });
     console.log( city3 );
output:

     /*
      city3 :

     {
       name: "beijing"
       __proto__ : { type : 'city'}
      }

     */

```




# ref
https://john-dugan.com/object-oriented-javascript-pattern-comparison/




