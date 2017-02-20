require is a function that will be familiar if you have used [NodeJS](https://nodejs.org/). You pass to it the name of an [NPM package](https://www.npmjs.com/) and it will import it. Example:

```javascript
var $ = require('jquery');
```

## Available Packages

The set of NPM packages that can currently be imported in HabitLab are listed at [[libraries]]. Note that you can also use remote JavaScript code using [`require_remote`](require_remote)

## Shorthands

The following shorthands can be used in interventions written with the intervention editor:

[`require_package`](require_package)

[`require_css`](require_css)