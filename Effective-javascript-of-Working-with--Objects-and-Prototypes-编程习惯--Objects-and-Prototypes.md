## UNDERSTAND THE DIFFERENCE BETWEEN PROTOTYPE, GETPROTOTYPEOF, AND __PROTO__

• C.prototype is used to establish the prototype of objects created by new C().

• Object.getPrototypeOf(obj) is the standard ES5 mechanism for retrieving obj’s prototype object.

• obj.__proto__ is a nonstandard mechanism for retrieving obj’s prototype object.

 A class is a design pattern consisting of a constructor function and an associated prototype.

```javascript
function User(name, passwordHash) {
    this.name = name;
    this.passwordHash = passwordHash;
}

User.prototype.toString = function() {
    return "[User " + this.name + "]";
};

User.prototype.checkPassword = function(password) {
    return hash(password) === this.passwordHash;
};

var u = new User("sfalken",
                 "0ef33ae791068ec64b502d6cb0191387");


Object.getPrototypeOf(u) === User.prototype; // true


```
A final note about prototype relationships: JavaScript programmers will often describe User as a class, even though it consists of little more than a function. Classes in JavaScript are essentially the combination of a constructor function (User) and a prototype object used to share methods between instances of the class (User.prototype).


The User function provides a public constructor for the class, and User.prototype is an internal implementation of the methods shared between instances. 

## STORE METHODS ON PROTOTYPES

不太好的写法：
```javascript
function User(name, passwordHash) {
    this.name = name;
    this.passwordHash = passwordHash;
    this.toString = function() {
        return "[User " + this.name + "]";
    };
    this.checkPassword = function(password) {
        return hash(password) === this.passwordHash;
    };
}

var u1 = new User(/* ... */);
var u2 = new User(/* ... */);
var u3 = new User(/* ... */);
``` 

Instead of sharing the toString and checkPassword methods via the prototype, each instance contains a copy of both methods, for a total of six function objects.

比较好的写法:
```javascript
function User(name, passwordHash) {
    this.name = name;
    this.passwordHash = passwordHash;
}

User.prototype.toString = function() {
    return "[User " + this.name + "]";
};

User.prototype.checkPassword = function(password) {
    return hash(password) === this.passwordHash;
};

``` 
The toString and checkPassword methods are created once and shared between all instances through their prototype.
Storing methods on a prototype makes them available to all instances without requiring multiple copies of the functions that implement them or extra properties on each instance object.

You might expect that storing methods on instance objects could optimize the speed of method lookups such as u3.toString(), since it doesn’t have to search the prototype chain to find the implementation of toString. However, modern JavaScript engines heavily optimize prototype lookups, so copying methods onto instance objects is not necessarily guaranteed to provide noticeable speed improvements. And instance methods are almost certain to use more memory than prototype methods.(把methods 放到prototype 而不是 instance 主要目的是为了节约内存开销 而不是提高速度。因为现代 javascript引擎已经做了优化，所以这部分开销可以忽略不计)

## USE CLOSURES TO STORE PRIVATE DATA

The properties of an object are automatically exposed, whereas the variables in a closure are automatically hidden.


## CALL SUPERCLASS CONSTRUCTORS FROM SUBCLASS CONSTRUCTORS

