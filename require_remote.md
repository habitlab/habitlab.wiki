Similar to [`require`](require) but you supply a URL to the JavaScript code instead. The module will be downloaded on first run, then cached for future uses. Here is an example:

```javascript
var d3 = require_remote('https://d3js.org/d3.v4.min.js');
alert('imported d3 version ' + d3.version);
```
