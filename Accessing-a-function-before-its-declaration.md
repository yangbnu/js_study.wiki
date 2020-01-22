##   1  
       var test02 = function(){
        console.log( typeof fun1 ); //undefined
        console.log( typeof fun2 ); //undefined
        console.log( typeof fun3 ); //undefined
        console.log( typeof fun4 ); //function
        console.log( typeof fun5 ); //undefined
        var fun1 = 3;
        var fun2 = {};
        var fun3 = function(){

        }
        function fun4(){
                function fun5(){
                }
        }
    }

    test02();

We can access the function fun even before we’ve defined it. We can do this because fun is defined as a function declaration, and the second step (listed previously in this section) indicates that functions created with function declarations are created and their identifiers registered when the current lexical environment is created, before any JavaScript code is executed. So even before we start executing our assert call, the fun function already exists.                  The JavaScript engine does this to make things easier for us as developers, allowing us to forward-reference functions and not burdening us with an exact order for placing functions. Functions already exist at the time our code starts executing.

## 2
   
```javascript

   var test03 = function(){

        console.log(typeof fun); // function
        
        var fun = 3;

        console.log(typeof fun); // number

        function fun(){
        }

        console.log(typeof fun); // number

   }
   test03();

In this case, because the identifier fun has been encountered in the second step when function declarations are registered, the value undefined isn’t assigned to the variable fun. This is why the first assertion, testing whether fun is a function, passes. After that, we have an assignment statement, var fun = 3, which assigns the number 3 to the identifier fun. By doing this, we lose the reference to the function, and from then on, the identifier fun refers to a number.
```

