Adapter  适配器模式

很容易在代码层面实现。你可以直接在你用来创建对象的工厂类里面做替换。

例子：

```javascript
旧系统的日志功能：
var LoggerFactory = {
    getLogger: function() {
        return window.console;
    },
    ...
};

/* 用法示例 */
var logger = LoggerFactory.getLogger();
logger.log("something to log");

改用新的日志系统:

var AjaxLogger = {
    sendLog: function() {
        var data = this.urlEncode(arguments);

        jQuery.ajax({
            url: "http://example.com/log",
            data: data
        });
    },

    urlEncode: function(arg) {
        ...
        return encodedData;
    },
    ...
};

使用 adapter 模式：

var AjaxLoggerAdapter = {
    log: function(arg) {
        AjaxLogger.sendLog(arg);
    }
};

/* 调整 LoggerFactory */

var LoggerFactory = {
    getLogger: function() {
        // 改变返回值
        return AjaxLoggerAdapter;
    },
    ...
};
 
```




