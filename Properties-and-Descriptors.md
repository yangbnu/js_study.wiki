
# property

* Value. Contains the value of the property.
* Get. The function that will be called when the value of the property is accessed.
* Set. The function that will be called when the value of the property is changed.

# descriptor

Additionally, properties can be…

* Writable. If false, the value of the property can not be changed.
* Configurable. If false, any attempts to delete the property or change its attributes (Writable, Configurable, or Enumerable) will fail.
* Enumerable. If true, the property will be iterated over when a user does  for (var prop in obj){} (or similar).
 
 Altogether these various attributes make up a property descriptor. For example, a simple descriptor might look something like the following:

```javascript
{
  value: "test",
  writable: true,
  enumerable: true,
  configurable: true
}

```
The three attributes (writable, enumerable, and configurable) are all optional and all default to true. Thus, the only property that you’ll need to provide will be, either, value or get and set.

Example Usage:

```javascript
var obj = {};
 
Object.defineProperty( obj, "value", {
  value: true,
  writable: false,
  enumerable: true,
  configurable: true
});
```

