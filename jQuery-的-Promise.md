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

**doneFilter:**

Type: Function()

A function that is called when the Deferred is resolved.

**failFilte:r**

Type: Function()

An optional function that is called when the Deferred is rejected.

**progressFilter:**

Type: Function()

An optional function that is called when progress notifications are sent to the Deferred.

 

* Description: 

Add handlers to be called when the Deferred object is resolved, rejected, or still in progress.

the deferred.then() method returns a new promise that can filter the status and values of a deferred through a function, replacing the now-deprecated deferred.pipe() method. The doneFilter and failFilter functions filter the original deferred's resolved / rejected status and values. The progressFilter function filters any calls to the original deferred's notify or notifyWith methods. These filter functions can return a new value to be passed along to the promise's .done() or .fail() callbacks, or they can return another observable object (Deferred, Promise, etc) which will pass its resolved / rejected status and values to the promise's callbacks. If the filter function used is null, or not specified, the promise will be resolved or rejected with the same values as the original.

Callbacks are executed in the order they were added. Since  deferred.then returns a Promise, other methods of the Promise object can be chained to this one, including additional  .then() methods.

if not clear the diff of Deferred and promise, please read the deferred.promise()

todo



## deferred.promise()

* 语法：

**deferred.promise( [target ] )**

**Returns: Promise **


* Description: 

Return a Deferred's Promise object.

The deferred.promise() method allows an asynchronous function to prevent other code from interfering with the progress or status of its internal request. The Promise exposes only the Deferred methods needed to attach additional handlers or determine the state (then, done, fail, always, pipe, progress, state and promise), but not ones that change the state (resolve, reject, notify, resolveWith, rejectWith, and notifyWith).

deferred.promise() 主要是防止其他函数改变内部状态。Promise 只暴露了那些不改变状态的方法。  

**the diff of Deferred and promise:**

A deferred object is an object than can create a promise and change its state to resolved or rejected. Deferreds are typically used if you write your own function and want to provide a promise to the calling code. You are the producer of the value.(deferred是生产者)

A promise is, as the name says, a promise about a future value. You can attach callbacks to it to get that value. The promise was "given" to you and you are the receiver of the future value.
You cannot modify the state of the promise. Only the code that created the promise can change its state.
(promise是未来的值的接收者，无法改变内部状态)

If target is provided ( deferred.promise( [target ] )), deferred.promise() will attach the methods onto it and then return this object rather than create a new one. This can be useful to attach the Promise behavior to an object that already exists.

下面这段说明了promise的使用场景：
If you are creating a Deferred, keep a reference to the Deferred so that it can be resolved or rejected at some point. Return only the Promise object via deferred.promise() so other code can register callbacks or inspect the current state.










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





