* ref
> https://developer.mozilla.org/en/docs/Web/JavaScript/Closures

* definition
> A closure is the combination of a function and the lexical environment within which that function was declared.

    function makeFunc() {
      var name = 'Mozilla';
      function displayName() {
       alert(name);
      }
     return displayName;
   }

    var myFunc = makeFunc();
    myFunc();

 










