## url_type(url);
* **_url_** - String of URL to analyze
* **_return_** - Returns type of protocol used in given URL


***

## Description
Usage of this function can be applied to analyze type of protocol used in given URL. Function can return these values.

Return Value | Protocols | Explanation |
|----------| ------------- |----------|
|http | HTTP | Hypertext Transfer Protocol used in URL |
|https | HTTPS | Hypertext Transfer Protocol Secure used in URL |
|ftp | FTP | File Transfer Protocol used in URL |
|www | WWW | World-Wide-Web Type of URL (Website can have either http or https) |
|file | FILE | File Type of URL (Website is probably accessed offline by your computer) |

## Examples
**1. Print type of url in console** (Easy)

```javascript
console.log(url_type("https://www.github.com"));
```
## Known bugs
_Nothing to fix here_