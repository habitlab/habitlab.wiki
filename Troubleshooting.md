## Extension is not building

Try running the following commands:

```
yarn
gulp clean
gulp
```

If still not building, run the following (note it will clear your local changes, so if you changed any files please back them up somewhere)

```
git reset --hard
git pull origin master
yarn
gulp clean
gulp
```

## Chrome asks me to disable Habitlab each time I start it up

This is because you've loaded the extension onto Chrome in developer mode. If you're working on the extension and don't want to see this message, remove it from chrome (go to `chrome://extensions` and click the delete button next to Habitlab), then load the extension onto [Opera](http://www.opera.com/) (install Opera, go to `chrome://extensions`, check the Developer Mode, and click the Load Unpacked Extension, and select the `habitlab/dist` folder)

Note that Opera doesn't show the URL within `chrome-extension://` pages. To fix this, open the developer console with `Command-Option-J`, then type `developer_options()` and ensure that the `Show URL bar on the bottom of extension pages` option is checked.

Or if you just want to use the extension under Chrome but not develop it, you can instead use the version from the [Chrome Store](http://habitlab.stanford.edu/chrome)

## Error Messages

`Refused to load the script 'http://localhost:35729/livereload.js?snipver=1' because it violates the following Content Security Policy directive: "script-src 'self' 'unsafe-eval'".`

This is a harmless error message that you will get if you have the LiveReload feature enabled. If you want to disable it, you can do so from the [options-dev](http://habitlab.github.io/to?tag=options-dev)