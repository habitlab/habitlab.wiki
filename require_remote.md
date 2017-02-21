Similar to [`require`](require) but you supply a URL to the JavaScript code instead. The module will be downloaded on first run, then cached for future uses. Here is an example:

```javascript
var d3 = require_remote('https://d3js.org/d3.v4.min.js');
alert('imported d3 version ' + d3.version);
```

You can alternatively specify the name of an npm package (optionally specifying a version), and it will be downloaded from [unpkg](https://unpkg.com/) [HabitLab 1.0.86 or above required]

```javascript
var d3 = require_remote('d3@4.6.0');
alert('imported d3 version ' + d3.version);
```