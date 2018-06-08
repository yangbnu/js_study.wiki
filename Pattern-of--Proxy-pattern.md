The Proxy pattern provides a surrogate or placeholder object for another object and controls access to this other object.

This pattern may look like overhead but it’s useful for performance purposes. The proxy serves as a guardian of the object (also called a “real subject”) and tries to have the real subject do as little work as possible.

client  ---->    proxy   ----->  the real subject

ref:
1. book : JavaScript Patterns

# Using 

 in quick search:

```javascript
    var proxy = {
      cacheData : [],
      delay : 30,
      timeout : null,
      getRequest : function(data){
         console.log(data);
         this.cacheData.push(data);

         if (!this.timeout) {
                     this.timeout = setTimeout(function () {
                         proxy.flush();
                     }, this.delay);
                     console.log(" this.timeout = "  + this.timeout);
         }

      },
      flush: function () {
               console.log("real call request " + this.cacheData.join(","));

              // clear timeout and queue
              this.timeout = null;
              this.cacheData = [];
       }

    }

    setTimeout(function () {
                 console.log( " call 1" );
                 proxy.getRequest("a");
                         }, 12);

    setTimeout(function () {
                  console.log( " call 2"  );
                  proxy.getRequest("ab");
                             }, 20);

     setTimeout(function () {
                       console.log( " call 3"  );
                       proxy.getRequest("abc");
                                  }, 21);

     setTimeout(function () {
                            console.log( " call 4"  );
                            proxy.getRequest("abcd");
                                       }, 100);



// output

 call 1
 a
 this.timeout = 67
 call 2
 ab
 call 3
 abc
 real call request a,ab,abc
 call 4
 abcd
 this.timeout = 68
 real call request abcd

```
