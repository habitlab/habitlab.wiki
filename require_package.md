`require_package` is a shorthand that ensures the necessary css is injected, and requires the NPM package. A list of NPM packages you can require in HabitLab are listed at [[libraries]].

Here is an example of using `require_package`:

```javascript
var swal = require_package('sweetalert2');

swal({
  title: 'Hello World',
  text: 'This is a sample intervention'
});
```

It is equivalent to a `require` statement and a `require_css` statement:

```javascript
var swal = require('sweetalert2');
require_css('bower_components/sweetalert2/dist/sweetalert2.css');

swal({
  title: 'Hello World'
  text: 'This is a sample intervention'
});
```

## Available Packages

* [sweetalert2](https://www.npmjs.com/package/sweetalert2)
* [jquery.terminal](https://www.npmjs.com/package/jquery.terminal)

See [here](https://github.com/habitlab/habitlab/blob/master/src/libs_common/css_packages.ls) for a complete list. If the library you want to use is not listed but is among the [available libraries](libraries) and [available CSS files](require_css), you can try using [`require`](require) and [`require_css`](require_css) instead.

And if you pass in the name of any library listed at [[libraries]] to `require_package`, it will behave identically to [`require`](require)

## See Also

[`require`](require) allows you to use NPM packages and HabitLab APIs

[`require_css`](require_css) itself is a shorthand for the async function `load_css_file` (in `libs_common/content_script_utils`)