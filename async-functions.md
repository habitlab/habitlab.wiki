Async functions are functions that return a Promise rather than a value.

Use `yield` to get values from async functions.

Within the HabitLab codebase, functions with the signature `cfy ->*` (in LiveScript) or `cfy(function*() {})` (in JavaScript) are async functions.

## Examples

### Getting Enabled Goals

For example, the function `get_enabled_goals()` in the library `libs_common/goal_utils` is an async function. So to use it, you can either do:

```javascript
var goal_utils = require('libs_common/goal_utils');

goal_utils.get_enabled_goals().then(function(goals) {
  console.log(goals);
});
```

Or, you can use [co](https://github.com/tj/co) and `yield`:

```javascript
var goal_utils = require('libs_common/goal_utils');
var co = require('co');

co(function*() {
  var goals = yield goal_utils.get_enabled_goals();
  console.log(goals);
});
```

### Loading CSS

We can use the `co` package and generator functions to write asynchronous code in a synchronous style:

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

The equivalent without generators would be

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

## See More

For more information, see the documentation for [cfy](https://github.com/gkovacs/cfy) and [co](https://github.com/tj/co)