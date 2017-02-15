You can pass to `require_style` a CSS spreadsheet, and it will inject it.

For example, this intervention will flip the page upside down using the CSS transform property:

```javascript
require_style(`
body {
  transform: rotate(180deg);
}
`)
```

## See Also

[`require_css`](require_css)