* Avoid declaring global variables. Declare variables as locally as possible.
尽量避免使用全局变量，尽可能使用局部变量

*   Always declare new local variables with var.
定义新的变量 记得用关键字 var, 否则该变量不是局部变量，而是全局变量了

* AVOID WITH
避免使用 with

```javascript
例子：
function status(info) {
    var widget = new Widget();
    with (widget) {
        setBackground("blue");
        setForeground("white");
        setText("Status: " + info); // ambiguous reference
        show();
    }
}

使用：
status("connecting"); // Status: connecting
Widget.prototype.info = "[[widget info]]";
status("connected");  // Status: [[widget info]]

正确的写法:

function status(info) {
    var w = new Widget();
    w.setBackground("blue");
    w.setForeground("white");
    w.addText("Status: " + info);
    w.show();
}
The behavior of this version is much more predictable. None of the variable references are sensitive to the contents of the object w. 

```
