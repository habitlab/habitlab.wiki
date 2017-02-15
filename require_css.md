`require_css` allows you to specify a path to a CSS file and ensure that it is loaded in a content script. Here is an example:

```javascript
var swal = require('sweetalert2');
require_css('bower_components/sweetalert2/dist/sweetalert2.css');

swal({
  title: 'Hello World',
  text: 'This is a sample intervention'
});
```

`require_css` is a shorthand for `load_css_file` (which is an [asynchronous function](async functions) that returns a promise). Here is the above example written with `load_css_file` instead:

```javascript
var swal = require('sweetalert2');
var {load_css_file} = require('libs_common/content_script_utils');

load_css_file('bower_components/sweetalert2/dist/sweetalert2.css').then(function() {
  swal({
    title: 'Hello World',
    text: 'This is a sample intervention'
  });
});
```

The above example can be rewritten using the `co` package and generator functions to write [asynchronous code](async functions) in a synchronous style:

```javascript
var swal = require('sweetalert2')
var co = require('co')
var {load_css_file} = require('libs_common/content_script_utils')

co(function*() {
  yield load_css_file('bower_components/sweetalert2/dist/sweetalert2.css');
  swal({
    title: 'Hello World',
    text: 'This is a sample intervention'
  });
});
```

## See Also

[`require_style`](require_style) allows you to inject a CSS stylesheet directly into the page from the intervention code

[`require_package`](require_package)

[`require`](require)