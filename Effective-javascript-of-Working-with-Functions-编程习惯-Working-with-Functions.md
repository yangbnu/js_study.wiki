* UNDERSTAND THE DIFFERENCE BETWEEN FUNCTION, METHOD, AND CONSTRUCTOR CALLS

What really happens in a method call is that the call expression itself determines the binding of this, also known as the call’s receiver.

```javascript
   var obj = {
       hello: function() {
           return "hello, " + this.username;
       },
       username: "AAA"
   };
   console.log(obj.hello() ); // "hello, AAA"

   var obj2 = {
       hello: obj.hello,
       username: "BBB"
   };
   console.log(obj2.hello() ); // "hello, BBB"

```

The expression obj2.hello() looks up the hello property of obj2—which happens to be the same function as obj.hello—but calls it with receiver obj2.
In general, calling a method on an object looks up the method and then uses the object as the method’s receiver.









