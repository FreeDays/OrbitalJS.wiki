## r_str(lng);
* **_lng_** - Length of string to return
* **_return_** - Returns pair of random letter and number


***

## Description
Function returns pair of random letter and number in given length. This function can be used as random string generator and this function is also used in `generateClass();` function

## Examples
**1. Print pair to element with id description** (Easy)

```javascript
window.onload = function() {
   e("#description").innerHTML = r_str(5);
};
```
## Known bugs
_Nothing to fix here_