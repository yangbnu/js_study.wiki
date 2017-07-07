ref: https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Statements/let

> The let statement declares a block scope local variable, optionally initializing it to a value.

# Syntax
> let var1 [= value1] [, var2 [= value2]] [, ..., varN [= valueN]];

# Description

let allows you to declare variables that are limited in scope to the block, statement, or expression on which it is used. This is unlike the var keyword, which defines a variable globally, or locally to an entire function regardless of block scope.

## Scoping rules

Variables declared by let have as their scope the block in which they are defined, as well as in any contained sub-blocks .Variables declared with var do not have block scope. In this way, let works very much like var. The main difference is that the scope of a var variable is the entire enclosing function:

Example 1:

```javascript
function varTest() {
  var x = 1;
  if (true) {
    var x = 2;  // same variable!  <--- @Line 1
    console.log(x);  // 2
  }
  console.log(x);  // 2
}

 @Line 1 : 
Local scope: ---> x:2



function letTest() {
  let x = 1;
  if (true) {
    let x = 2;  // different variable <--- @Line 2
    console.log(x);  // 2
  }
  console.log(x);  // 1
}

@Line 2
Block scope: ---> x:2
Local scope: ---> x:1

```
Example 2:

```javascript
 self.test02 = function (){ 
            var j=5
            for(let i=5; i>=0; i--,j--) {     
               setTimeout(function() { 
                  console.log("i = " + i); //  <--- @Line 1
                  console.log("j = " + j); //  <--- @Line 2
                  i = -10;                
                  j = -10;
               }, (i*500));
            } // end for
         }
         self.test02();

output:

@Line 1   Block scope: ---> i = 0 
@Line 2   Local scope: ---> j = -1
@Line 1   Block scope: ---> i = 1 
@Line 2   Local scope: ---> j = -10
@Line 1   Block scope: ---> i = 2 
@Line 2   Local scope: ---> j = -10
... ...
@Line 1   Block scope: ---> i = 5 
@Line 2   Local scope: ---> j = -10


``` 

# Temporal dead zone and errors with let

1. Redeclaring the same variable within the same function or block scope raises a SyntaxError.

```javascript
        self.test02_02 = function(){
            let mytest = 0;
            let mytest = 1; //Uncaught SyntaxError: Identifier 'mytest' has already been declared
        }
```

2. let bindings are not subject to Variable Hoisting

```javascript
function do_something() {
  console.log(bar); // undefined
  console.log(foo); // ReferenceError: foo is not defined
  var bar = 1;
  let foo = 2;
}

You may encounter errors in switch statements because there is only one underlying block.

switch(x) {
  case 0:
    let foo;
    break;
    
  case 1:
    let foo; // SyntaxError for redeclaration.
    break;
}
```


3. dead zone
```javascript
function test(){
   var foo = 33;
   if (true) {
      let foo = (foo + 55); // ReferenceError: foo is not defined
   }
}
test();

function go(n) {
  // n here is defined!
  console.log(n); // Object {a: [1,2,3]}

  for (let n of n.a) { // ReferenceError: n is not defined
    console.log(n);
  }
}

go({a: [1, 2, 3]});
```

4. others

```javascript
 self.test02_02 = function(){
         var fmyObject = {};
         let obj = new fmyObject(); //Uncaught TypeError: fmyObject is not a constructor
        }
```



