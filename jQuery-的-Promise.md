## $.Deferred()

* 语法：
**jQuery.Deferred( [beforeStart] )**

**Returns: Deferred**

**beforeStart :**
> Type: Function( Deferred deferred )

> A function that is called just before the constructor returns.
 
* Description:
> A factory function that returns a chainable utility object with methods to register multiple callbacks into callback queues, invoke callback queues, and relay the success or failure state of any synchronous or asynchronous function.

>  factory creates a new deferred object.
> （生成一个deferred对象。）

## deferred.done()
指定操作成功时的回调函数(done()相当于success方法)

* 语法：

**deferred.done( doneCallbacks [, doneCallbacks ] )**

**Returns: Deferred**

**doneCallbacks : **
> Type: Function()

> A function, or array of functions, that are called when the Deferred is resolved.



**doneCallbacks : **
> Type: Function()

> Optional additional functions, or arrays of functions, that are called when the Deferred is resolved.

```javascript
                function pause(milliseconds) {
                	var dt = new Date();
                	while ((new Date()) - dt <= milliseconds) { /* Do nothing */ }
                }

                var f1 = function(){
                   pause(500);
                   console.log("before Deferred obj created");
                }
                var f2 = function(){
                    console.log("the Deferred is resolved");
                }
                var f3 = function(){
                     console.log("the Deferred is resolved in others");
                }

                var dfd = $.Deferred(f1);   <<---------   beforeStart
                console.log("Deferred obj created");
                dfd.done(f2,f3);            <<---------   doneCallbacks
                setTimeout(dfd.resolve,500);
                console.log("done");

output (输出):

before Deferred obj created
Deferred obj created
done
the Deferred is resolved
the Deferred is resolved in others


``` 

## deferred.fail() 
When the Deferred is rejected, the failCallbacks are called. (指定操作失败时的回调函数)

* 语法：

**deferred.fail( failCallbacks [, failCallbacks ] )**

**Returns: Deferred**

**failCallbacks**

Type: Function()

A function, or array of functions, that are called when the Deferred is rejected.

**failCallbacks**

Type: Function()

Optional additional functions, or arrays of functions, that are called when the Deferred is rejected.

```javascript
                function pause(milliseconds) {
                	var dt = new Date();
                	while ((new Date()) - dt <= milliseconds) { /* Do nothing */ }
                }

                var f1 = function(){
                   pause(500);
                   console.log("before Deferred obj created");
                }
                var f2 = function(){
                    console.log("the Deferred is resolved");
                }
                var f3 = function(){
                     console.log("the Deferred is resolved in others");
                }
                var f4 = function(data){
                     console.log("the Deferred is rejected : " + data);
                 }
                var f5 = function(data){
                      console.log("the Deferred is rejected in others : " + data);
                 }

                var dfd = $.Deferred(f1);
                console.log("Deferred obj created");
                dfd.done(f2,f3);
                dfd.fail(f4,f5);
                setTimeout(function(){
                   dfd.reject("reject data");
                },500);
                console.log("done");

output (输出):

before Deferred obj created
Deferred obj created
done
the Deferred is rejected : reject data
the Deferred is rejected in others : reject data

```

## deferred.then()

* 语法：

**deferred.then( doneFilter [, failFilter ] [, progressFilter ] )**

**Returns: Promise**

**doneFilter**

Type: Function()

A function that is called when the Deferred is resolved.

**failFilter**

Type: Function()

An optional function that is called when the Deferred is rejected.

**progressFilter**

Type: Function()

An optional function that is called when progress notifications are sent to the Deferred.


* Description: 

Add handlers to be called when the Deferred object is resolved, rejected, or still in progress.


## deferred.reject()

* 语法：

**deferred.reject( [args ] )**

**Returns: Deferred**

* Description: 

Reject a Deferred object and call any failCallbacks with the given args.

When the Deferred is rejected, any failCallbacks added by deferred.then() or deferred.fail() are called.

Callbacks are executed in the order they were added. 

Each callback is passed the args from the deferred.reject() call. 

Any failCallbacks added after the Deferred enters the rejected state are executed immediately when they are added, using the arguments that were passed to the deferred.reject() call.

```javascript

               function pause(milliseconds) {
                	var dt = new Date();
                	while ((new Date()) - dt <= milliseconds) { /* Do nothing */ }
                }
                var f1 = function(){
                   console.log("before Deferred obj created");
                }
                var f2 = function(){
                    console.log("the Deferred is resolved");
                }
                var f3 = function(){
                     console.log("the Deferred is rejected f3 ");
                }
                var f4 = function(data){
                      console.log("the Deferred is rejected in f4 : " + data);
                 }
                var f5 = function(data){
                      console.log("the Deferred is rejected in f5 : " + data);
                 }
                var f6 = function(data){
                       console.log("the Deferred is done in f6 : " + data);
                  }

                var dfd = $.Deferred(f1);

                dfd.done(f2).fail(f4);
                dfd.fail(f3);
                setTimeout(function(){
                   dfd.reject("reject data");
                   pause(600);
                   dfd.fail(f5);
                   console.log("add the fail f5");
                   dfd.done(f6);
                },500);

output (输出):

before Deferred obj created
the Deferred is rejected in f4 : reject data
the Deferred is rejected f3 
the Deferred is rejected in f5 : reject data
add the fail f5

``` 

## deferred.resolve()

**deferred.resolve( [args ] )**

**Returns: Deferred**

When the Deferred is resolved, any doneCallbacks added by deferred.then() or deferred.done() are called. Callbacks are executed in the order they were added. Each callback is passed the args from the deferred.resolve(). Any doneCallbacks added after the Deferred enters the resolved state are executed immediately when they are added, using the arguments that were passed to the deferred.resolve() call.

```javascript
                function pause(milliseconds) {
                	var dt = new Date();
                	while ((new Date()) - dt <= milliseconds) { /* Do nothing */ }
                }
                var f1 = function(){
                   console.log("before Deferred obj created");
                }
                var f2 = function(){
                    console.log("the Deferred is resolved f2");
                }
                var f3 = function(){
                     console.log("the Deferred is resolved f3 ");
                }
                var f4 = function(data){
                      console.log("the Deferred is rejected in f4 : " + data);
                 }
                var f5 = function(data){
                      console.log("the Deferred is rejected in f5 : " + data);
                 }
                var f7 = function(data){
                       console.log("the Deferred is resolved in f7 : " + data);
                  }
                var f6 = function(data){
                       console.log("the Deferred is done in f6 : " + data);
                  }

                var dfd = $.Deferred(f1);

                dfd.done(f2).fail(f4);      <---  done f2
                dfd.done(f3).fail(f7);      <---  done f3
                setTimeout(function(){
                   dfd.resolve("resolve data");
                   pause(600);
                   dfd.fail(f5);
                   dfd.done(f6);            <---  done f6
                   console.log("add the done f6");
                },500);

output (输出):
before Deferred obj created
the Deferred is resolved f2
the Deferred is resolved f3
the Deferred is done in f6 : resolve data
add the done f6




```





