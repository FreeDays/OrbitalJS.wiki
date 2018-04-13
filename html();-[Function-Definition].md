## html(element, string);
* **_element_** - Element(s) to change content
* **_string_** - String with wanted modified content
* **_return_** - Change or return innerHTML of given element


***

## Description
Change or return innerHTML of given element. If string is missing, the function will return only current innerHTML of element. If string is specified, then innerHTML of given element will be replaced with string specified in function.

## Examples
**1. Colorize element with id text** (Easy)

```javascript
html(e("#text"), "Hello World!");
```
## Known bugs
_Nothing to fix here_