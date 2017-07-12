## 1. Function.prototype.apply

### Syntax
> function.apply(thisArg, [argsArray])

e.g.
```javascript
var nextStep = function (order) {
     if(order == 'open')
     {
        this.status = 'upcoming';
     }
     else if(this.status == 'upcoming')
     {
        this.status = 'current';
     }
     else if(this.status == 'current')
     {
        this.status = 'Completed';
     }

     console.log(this.name +" : " + this.status);
};

var job1 ={ name : 'A', status : 'current'};
var job2 ={ name : 'B', status : 'upcoming'};
nextStep.apply(job1,['open']); //A : upcoming
nextStep.apply(job2,[void 0]); //B : current
nextStep.apply(job2,[void 0]); //B : Completed
```


## 2. Function.prototype.call

### Syntax
> function.call(thisArg, arg1, arg2, ...)



















