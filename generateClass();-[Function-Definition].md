## generateClass(length);
* **_length_** - Length of class name
* **_return_** - Returns randomly generated class name in given length


***

## Description
This function can generate class name in given length. Class name consist of pairs of random letters and numbers.

## Examples
**1. Assign to all classes randomly generated class name** (Medium)

```javascript
var classes = e(".myClasses");
for (var i = 0; i < classes.length; i++) {
   classes[i].className = generateClass(8);
}
```

**[2. Live Example](https://www.iijt.eu/Examples/generateclass.html)**
## Known bugs
_Nothing to fix here_