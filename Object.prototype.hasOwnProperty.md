1.  Definition 定义 

The hasOwnProperty() method returns a boolean indicating whether the object has the specified property as own (not inherited) property.

2. example 例子

```JavaScript
const object1 = new Object();
object1.property1 = 42;

console.log(object1.hasOwnProperty('property1'));
// expected output: true

console.log(object1.hasOwnProperty('toString'));
// expected output: false

console.log(object1.hasOwnProperty('hasOwnProperty'));
// expected output: false
```

