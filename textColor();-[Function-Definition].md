## textColor(element, colorValue);
* **_element_** - Element(s) to colorize
* **_colorValue_** - Color value
* **_return_** - Colorize text of given element


***

## Description
Colorize text of given element with color value.

Color Support | Example |
|----------| ------------|
|Hexadecimal | #00cc89 |
|RGB | rgb(255,255,255); |
|RGBA | rgba(0,0,0,0); |
|HSL | hsl(20,20,20); |
|HWB | hwb(0,0%,0%); |
|CMYK | cmyk(100%,0%,0%,0%); |
|NCol | R0,0%,0% |

**Natural colors (NCol) is an initiative from W3Schools. The system is designed to make it easier to select HTML colors.
NCol specifies colors using a color letter with a number to specify the distance (in percent) from the color.
We support W3's JS color library - [w3color.js](https://www.w3schools.com/lib/w3color.js)**

## Examples
**1. Colorize element with id text** (Easy)

```javascript
textColor(e("#text"), "#00FFFF");
```
## Known bugs
_Nothing to fix here_