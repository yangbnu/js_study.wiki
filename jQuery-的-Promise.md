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

* 语法：

**deferred.done( doneCallbacks [, doneCallbacks ] )**

**Returns: Deferred**

**doneCallbacks : **
> Type: Function()

> A function, or array of functions, that are called when the Deferred is resolved.

指定操作成功时的回调函数(done()相当于success方法)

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

* 语法：

**deferred.fail( failCallbacks [, failCallbacks ] )**

**Returns: Deferred**


指定操作失败时的回调函数


## deferred.then()

deferred.then( doneFilter [, failFilter ] [, progressFilter ] )

Description: 
> Add handlers to be called when the Deferred object is resolved, rejected, or still in progress.


