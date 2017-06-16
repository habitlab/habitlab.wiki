Async functions are functions that return a Promise rather than a value.

Use `await` to get values from async functions.

Within the HabitLab codebase, functions with the signature `->>` (in LiveScript) or `async function() {}` (in JavaScript) are async functions.

## Examples

### Getting Number of Visits to Current Domain Today

For example, the function `get_visits_to_current_domain_today()` in the library `libs_common/time_spent_utils` is an async function. So to use it, you can do:

```javascript
var time_spent_utils = require('libs_common/time_spent_utils');

var num_visits = await time_spent_utils.get_visits_to_current_domain_today();
alert('You have visited this site ' + num_visits + ' times today');
```

Alternatively, you can use Promises directly:

```javascript
var time_spent_utils = require('libs_common/time_spent_utils');

time_spent_utils.get_visits_to_current_domain_today().then(function(num_visits) {
  alert('You have visited this site ' + num_visits + ' times today');
});
```

Note that you can only use await in the topmost context (as it is implicitly wrapped in a generator), or within an async function. You can use [cfy](https://github.com/gkovacs/cfy) and [co](https://github.com/tj/co) to solve this.

```javascript
var time_spent_utils = require('libs_common/time_spent_utils');

(async function() {
  var num_visits = await time_spent_utils.get_visits_to_current_domain_today();
  alert('You have visited this site ' + num_visits + ' times today');
})();
```

## Writing Async Functions

Use [cfy](https://github.com/gkovacs/cfy)

```javascript
async function foo() {
  return 3; // returns a promise containing the value 3
}
```

## See More

For more information, see the documentation for [cfy](https://github.com/gkovacs/cfy) and [co](https://github.com/tj/co)