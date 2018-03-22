## stringBlast(_**string**_);
* **_string_** - String to encode
* **_return_** - Returns encoded string

***
### [IMPORTANT] - Please note that this function is for low-level encoding. It's recommended to encode only basic informations such as names, phone numbers or description of something. If you wish to use this function for passwords or credit card details, only on your own responsibility.

## Description
Blasts the string with random letter change. The system of changing is everytime random. Returning string can be in less or more length than original string.

## Examples
**1. Alert blasted name** (Easy)

```javascript
window.onload = function() {
   alert(stringBlast("Chandra Louise"));
}; 
```
**[2. Live Example](https://www.iijt.eu/Examples/stringBlast.html)**

## Known bugs
_Nothing to fix here_