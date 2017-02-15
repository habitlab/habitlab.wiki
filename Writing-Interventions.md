You can write new interventions within HabitLab by visiting the [intervention-editor](http://habitlab.github.io/to?tag=intervention-editor)

Interventions are written in JavaScript. You can learn JavaScript [here](https://www.javascript.com/try).

You can find the code for built-in interventions at [src/interventions](https://github.com/habitlab/habitlab/tree/master/src/interventions/)

The examples on this page were intended for HabitLab version 1.0.74 or above. You can check your version of HabitLab at chrome://extensions - if it is outdated, you can force an update by checking the `Developer Mode` checkbox in Chrome and then clicking `Update extensions now` and waiting a few minutes, or by uninstalling then [reinstalling](https://habitlab.github.io/chrome).

# Examples

## JavaScript

### Change Background Color using jquery

Here is an example (for youtube) that will turn the background red

```javascript
var $ = require('jquery');
$('body').css('background-color', 'red');
```

Here, [`require`](require) allows you to use [[libraries]] (such as [jquery](http://api.jquery.com/)) that are included in HabitLab to make it easier to write interventions.

### Flip page upside down using a stylesheet

```javascript
require_style(`
  body {
    transform: rotate(180deg);
  }
`)
```

Here, [`require_style`](require_style) allows you to inject a CSS stylesheet into the page.

### Show a Dialog using sweetalert2

Here is another example intervention (tested on youtube and buzzfeed) that shows a [sweetalert2](https://limonte.github.io/sweetalert2/) dialog

```javascript
var swal = require_package('sweetalert2');

swal({
  title: 'Hello World',
  text: 'This is a sample intervention'
})
```

Here, [`require_package`](require_package) is a shorthand that ensures the necessary css is injected, and uses [`require`](require) to use [sweetalert2](https://limonte.github.io/sweetalert2/), which is one of the [[libraries]] included in HabitLab.

### Show a Button using Polymer Components

This intervention uses a [Polymer](https://www.polymer-project.org/1.0/) component ([`paper-button`](https://www.webcomponents.org/element/PolymerElements/paper-button)) to show a button in the top-left corner of the page. When clicked, the button will show an alert.

```javascript
require_component('paper-button');

var $ = require('jquery');

var button = $('<paper-button>').text('Click me').css({
  'background-color': 'red',
  'color': 'white',
  'z-index': 9007199254740991,
  'position': 'fixed',
  'top': '0px',
  'left': '0px'
});

button.click(function() {
  alert('button was clicked');
})

$('body').append(button);
```

Here, [`require_component`](require_component) allows us to use Polymer [[components]] (which are essentially custom HTML tags). The list of available components is at [[components]].

### Defining Custom Polymer Components in Interventions

Here is an example where we define a custom [Polymer](https://www.polymer-project.org/1.0/) component and use it within the intervention. This intervention will display a counter displaying the number of seconds spent on the page with white text on a black background in the top-left corner:

```javascript
var $ = require('jquery');

define_component(`
  <style>
    .white_on_black {
      color: white;
      background-color: black;
      position: fixed;
      top: 0px;
      left: 0px;
      height: 30px;
      z-index: 9007199254740991;
    }
  </style>
  <template>
    <div class="white_on_black">
      Hello you've been here for {{seconds_elapsed}} seconds
    </div>
  </template>
`, {
  is: 'custom-component',
  properties: {
    seconds_elapsed: {
      type: Number,
      value: 0
    }
  },
  ready: function() {
    var self = this
    setInterval(function() {
      self.seconds_elapsed += 1
    }, 1000)
  }
})


var custom_component = $('<custom-component>');
$('body').append(custom_component);
```

Here, [`define_component`](define_component) is used for defining a custom Polymer component. It takes as first argument a string that describes the HTML (style and template) that the component should contain, and the second argument is an object with fields that define its name, properties, methods, and events.

## More Examples

You can find the code for built-in interventions at [src/interventions](https://github.com/habitlab/habitlab/tree/master/src/interventions/)

# Adding new interventions to this page

To add new files to this page, upload files [here](https://www.dropbox.com/request/gqIpKLEHo8u64E8SZvlG) and view them [here](https://www.dropbox.com/sh/l1kfqfqdrwhowhz/AAAaelBVB29fxdvxpG3Jj7cca?dl=0)
