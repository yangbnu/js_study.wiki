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


## Classical inheritance with Object.create()

Use Object.create to construct the subclass prototype object to avoid calling the superclass constructor.
This is a common phenomenon with subclasses: The superclass constructor should only be invoked from the subclass constructor, not when creating the subclass prototype.（父类的构造函数仅仅当 子类构造函数被调用到的时候调用，在构造子类的prototype的时候调用是不合适的：因为有的时候父类会有一些特殊的初始写在父类的构造函数里，如果生成子类的prototype时就调用了，有可能产生问题）

```javascript
// Shape - superclass
function Shape() {
  this.x = 0;
  this.y = 0;
}

// superclass method
Shape.prototype.move = function(x, y) {
  this.x += x;
  this.y += y;
  console.info('Shape moved.');
};

// Rectangle - subclass
function Rectangle() {
  Shape.call(this); // call super constructor.
}

// subclass extends superclass
Rectangle.prototype = Object.create(Shape.prototype); //为了避免调用Shape的构造函数，这里并没有调用 shape的构造函数
Rectangle.prototype.constructor = Rectangle; //在上一步 Rectangle.prototype.constructor 被覆盖

var rect = new Rectangle();

console.log('Is rect an instance of Rectangle?',
  rect instanceof Rectangle); // true
console.log('Is rect an instance of Shape?',
  rect instanceof Shape); // true
rect.move(1, 1); // Outputs, 'Shape moved.'

```




