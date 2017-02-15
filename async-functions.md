Async functions are functions that return a Promise rather than a value.

Use `yield` to get values from async functions.

Within the HabitLab codebase, functions with the signature `cfy ->*` (in LiveScript) or `cfy(function*() {})` (in JavaScript) are async functions.

## Examples

### Getting Enabled Goals

For example, the function `get_enabled_goals()` in the library `libs_common/goal_utils` is an async function. So to use it, you can either do:

```javascript
var goal_utils = require('libs_common/goal_utils');

goal_utils.get_enabled_goals().then(function(goals) {
  alert('enabled goals are ' + Object.keys(goals).join(','));
});
```

Or, you can use `yield`

```javascript
var goal_utils = require('libs_common/goal_utils');
var goals = yield goal_utils.get_enabled_goals();
alert('enabled goals are ' + Object.keys(goals).join(','));
});
```

Note that you can only use yield in the topmost context, or within an async function. You can use [cfy](https://github.com/gkovacs/cfy) and [co](https://github.com/tj/co) to solve this.

```javascript
var goal_utils = require('libs_common/goal_utils');

co(function*() {
  var goals = yield goal_utils.get_enabled_goals();
  alert('enabled goals are ' + Object.keys(goals).join(','));
});
```

## Writing Async Functions

Use [cfy](https://github.com/gkovacs/cfy)

## See More

For more information, see the documentation for [cfy](https://github.com/gkovacs/cfy) and [co](https://github.com/tj/co)