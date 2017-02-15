You can pass to `require_style` a CSS spreadsheet, and it will inject it. If what you want to inject is a CSS file, use [`require_css`](require_css) instead

## Examples

### Flip the page upside down

For example, this intervention will flip the page upside down using the CSS [transform](https://css-tricks.com/almanac/properties/t/transform/) property:

```javascript
require_style(`
  body {
    transform: rotate(180deg);
  }
`)
```

### Flip the page upside down (without require_style)

`require_style` is a shorthand for `load_css_code` from [`libs_common/content_script_utils`](https://github.com/habitlab/habitlab/blob/master/src/libs_frontend/content_script_utils.ls) (which is an [asynchronous function](async functions) that returns a promise). Here is the above example written with `load_css_code` instead:

```javascript
var {load_css_code} = require('libs_common/content_script_utils');
var co = require('co');

co(function*() {
  yield load_css_code(`
    body {
      transform: rotate(180deg);
    }
  `);
});
```

## See Also

[`require_css`](require_css) allows you to inject CSS files from the intervention code