This wiki contains tips for developers working on HabitLab

## Developer Options Page

After installing Habitlab, visit the [developer options page](http://habitlab.github.io/to?tag=options-dev) which has some configuration options useful for developers.

You can alternatively visit it by opening the developer console (`Command-Option-J` on macOS, or `Control-Shift-J` on Windows) and typing `developer_options()`

## web+habitlab: URL scheme

If you visit the [developer options page](http://habitlab.github.io/to?tag=options-dev) and click the button `Register Protocol Handler for web+habitlab`, then you can simply type in URLs like `web+habitlab:options.html` or `web+habitlab:options-dev` or `web+habitlab:index.html?tag=popup-view`

You can alternatively use [habitlab.github.io/to?q=options.html](http://habitlab.github.io/to?q=options.html) or [habitlab.github.io/to?tag=popup-view](habitlab.github.io/to?tag=popup-view)

To pass in parameters, you can either use `web+habitlab:goal-progress-view?goal=facebook/spend_less_time` or [habitlab.github.io/to?tag=goal-progress-view&goal=facebook/spend_less_time](http://habitlab.github.io/to?tag=goal-progress-view&goal=facebook/spend_less_time)

Alternative URL schemes include:

* [tr.im/hab?options-view](http://tr.im/hab?options-view)
* [tr.im/hab?tag=options-view](http://tr.im/hab?tag=options-view)
* [habitlab.github.io/to?options-view](http://habitlab.github.io/to?options-view)
* [habitlab.github.io/to?tag=options-view](http://habitlab.github.io/to?tag=options-view)

To save you more typing, you can go to the chrome search engines page at `chrome://settings/searchEngines` and add a search engine titled `HabitLab` with keyword `h`, and URL `https://habitlab.github.io/to?q=%s`. Now you can just type `h` followed by a space, and the name of the tag, and press enter.

## Automatically Refresh Pages as Files Change

Go to [options-dev](http://habitlab.github.io/to?tag=options-dev) and check `Automatically refresh pages as files are updated`. Ensure that gulp is running. Now if you load a component via `index.html?tag=`, for example, [index.html?tag=options-view](http://habitlab.github.io/to?tag=options-view) then the page will automatically refresh when you edit and save a component (you may need to wait up to 5 seconds for gulp to recompile the file).

## Debug Terminal

First open the developer options page. Ensure the Show Debug Terminal option is checked.

Then when you are on a page where an intervention is deployed, click the Habitlab button in the Chrome toolbar, and go to the `Debug` tab. It will show a terminal which will help you debug interventions. Type `#help` in the terminal for more information.

## Useful Extensions for Development

[LiveScript Console](https://chrome.google.com/webstore/detail/livescriptconsole/omnmkagnicpcpefgjdhngmjjoofoknfp) or [CoffeeScript Console 3](https://chrome.google.com/webstore/detail/coffeescript-console-3/paafmmbmdepbicdheoakjepmcjnclegh) let you compile and run LiveScript directly from the Chrome developer console.

[Extensions Reloader](https://chrome.google.com/webstore/detail/extensions-reloader/fimgfedafeadlieiabdeeaodndnlbhid) lets you reload extensions without leaving the current page

[LivePage](https://github.com/gkovacs/LivePage)

## Visual Studio Code

For Visual Studio Code, install the LiveScript Language Support and HtmlHint packages
