## * UNDERSTAND THE DIFFERENCE BETWEEN FUNCTION, METHOD, AND CONSTRUCTOR CALLS

What really happens in a method call is that the call expression itself determines the binding of this, also known as the call’s receiver:

```javascript
   var obj = {
       hello: function() {
           return "hello, " + this.username;
       },
       username: "AAA"
   };
   console.log(obj.hello() ); // "hello, AAA" : calls it with receiver obj

   var obj2 = {
       hello: obj.hello,
       username: "BBB"
   };
   console.log(obj2.hello() ); // "hello, BBB" :  calls it with receiver obj2

```

The expression obj2.hello() looks up the hello property of obj2—which happens to be the same function as obj.hello—but calls it with receiver obj2.
In general, calling a method on an object looks up the method and then uses the object as the method’s receiver.

Since methods are nothing more than functions called on a particular object, there is no reason why an ordinary function can’t refer to this:

```javascript
function hello() {
    return "hello, " + this.username;
}

hello(); // "hello, undefined"

var obj1 = {
    hello: hello,
    username: "AAA"
};
obj1.hello(); // "hello, AAA"

var obj2 = {
    hello: hello,
    username: "BBB"
};
obj2.hello(); // "hello, BBB"


```

one use of functions is as constructors. Just like methods and plain functions, constructors are defined with function:

```javascript
function User(name, age) {
    this.name = name;
    this.age = age;
}

var u = new User("AAA",18);
u.name; // "AAA"

```

Unlike function calls and method calls, a constructor call passes a brand-new object as the value of this, and implicitly returns the new object as its result. (和作为对象属性调用 或者 直接调用 不一样， 通过构造函数调用会分配新的对象空间，并返回这个新的对象。即 this 是重新分配一个新的)

> 主要有两点：

> 1.Method calls provide the object in which the method property is looked up as their receiver.

> 2.Constructors are called with new and receive a fresh object as their receiver.

## * GET COMFORTABLE USING HIGHER-ORDER FUNCTIONS 
应该熟练掌握 数组相关的简便方法：

1.   Array.prototype.map()

> The map() method creates a new array with the results of calling a provided function on every element in the calling array.

```javascript
var numbers = [1, 4, 9];
var doubles = numbers.map(function(num) {
  return num * 2;
});

// doubles is now [2, 8, 18]
// numbers is still [1, 4, 9]
```

2.  Array.prototype.filter()

> The filter() method creates a new array with all elements that pass the test implemented by the provided function.

```javascript
function isBigEnough(value) {
  return value >= 10;
}

var filtered = [12, 5, 8, 130, 44].filter(isBigEnough);
// filtered is [12, 130, 44]

```

3. Array.prototype.forEach()

> The forEach() method executes a provided function once for each array element.

```javascript

var array1 = ['a', 'b', 'c'];

array1.forEach(function(element,index) {
  console.log(element +"   " + index);
});

// expected output: "a"
// expected output: "b"
// expected output: "c"
```

4.  Array.prototype.sort()
> The sort() method sorts the elements of an array in place and returns the array. 
```javascript
[3, 1, 4, 1, 5, 9].sort(function(x, y) {
    if (x < y) {
        return -1;
    }
    if (x > y) {
        return 1;
    }
    return 0;
}); // [1, 1, 3, 4, 5, 9]
``` 

5. Array.prototype.join()

The join() method creates and returns a new string by concatenating all of the elements in an array (or an array-like object), separated by commas or a specified separator string.

把数组转换成字符串并以指定的符号连接起来。

```javascript
var a = ['Wind', 'Rain', 'Fire'];
a.join();      // 'Wind,Rain,Fire'
a.join(', ');  // 'Wind, Rain, Fire'
a.join(' + '); // 'Wind + Rain + Fire'
a.join('');    // 'WindRainFire'

```

6. Array.prototype.concat()

> The concat() method is used to merge two or more arrays. This method does not change the existing arrays, but instead returns a new array.

把两个或者更多的数组合并
```javascript
var num1 = [1, 2, 3],
    num2 = [4, 5, 6],
    num3 = [7, 8, 9];

var nums = num1.concat(num2, num3);

console.log(nums); 
// results in [1, 2, 3, 4, 5, 6, 7, 8, 9]
```

