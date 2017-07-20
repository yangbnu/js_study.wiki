constructors are still just functions but invoked with new. If you forget new when you invoke a constructor that is not going to cause syntax or runtime errors but might lead to logical errors and unexpected behavior.

##  That’s because when you forget new, this inside the constructor will point to the global object. (In browsers this will point to window.)


```javascript
// constructor
function Waffle() {
    this.tastes = "yummy";
}

// a new object
var good_morning = new Waffle();
console.log(typeof good_morning); // "object"
console.log(good_morning.tastes); // "yummy"

// antipattern:
// forgotten `new`
var good_morning = Waffle();
console.log(typeof good_morning); // "undefined"
console.log(window.tastes); // "yummy"
```

> in strict mode this will no longer point to the global object.

***

example 2

```javascript
function Waffle() {
    return {
        tastes: "yummy"
    };
}
```

Using any of the implementations above Waffle() always returns an object, regardless of how it’s called:

```javascript
 var first = new Waffle(),
    second = Waffle();
console.log(first.tastes); // "yummy"
console.log(second.tastes); // "yummy"
```

**The problem with this pattern is that the link to the prototype is lost**, so any members you add to the Waffle() prototype will not be available to the objects.









