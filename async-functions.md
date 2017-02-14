Async functions are functions that return a Promise rather than a value.

Use `yield` to get values from async functions.

Within the HabitLab codebase, functions with the signature `cfy ->*` (in LiveScript) or `cfy(function*() {})` (in JavaScript) are async functions.

For more information, see the documentation for [cfy](https://github.com/gkovacs/cfy) and [co](https://github.com/tj/co)