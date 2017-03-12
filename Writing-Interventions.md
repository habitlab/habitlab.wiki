You can write new interventions within HabitLab by visiting the [intervention-editor](http://habitlab.github.io/to?tag=intervention-editor) (you need to [install HabitLab](https://habitlab.stanford.edu/chrome) first)

You can find the code for built-in interventions at [src/interventions](https://github.com/habitlab/habitlab/tree/master/src/interventions/)

## Examples

Interventions are written in JavaScript. You can find tutorials which teach you JavaScript and web development [here](Technologies).

The examples on this page were intended for HabitLab version 1.0.75 or above. You can check your version of HabitLab at chrome://extensions - if it is outdated, you can force an update by checking the `Developer Mode` checkbox in Chrome and then clicking `Update extensions now` and waiting a few minutes, or by uninstalling then [reinstalling](https://habitlab.github.io/chrome).

### Show an alert

This intervention will show an alert saying "Hello World" when you visit the website.

```javascript
alert("Hello World");
```

### Flip page upside down

This intervention (tested on youtube and buzzfeed) will flip the page upside down.

```javascript
document.body.style.transform = 'rotate(180deg)';
```

### Flip page upside down using a stylesheet

This is the same as the intervention above, but implemented by injecting CSS code into the page.

```javascript
require_style(`
  body {
    transform: rotate(180deg);
  }
`)
```

Here, [`require_style`](require_style) allows you to inject CSS code into the page.

### Flip page upside down using jquery

This is the same as the intervention above, but implemented with jquery.

```javascript
var $ = require('jquery');

$('body').css('transform', 'rotate(180deg)');
```

Here, [`require`](require) allows you to use [[libraries]] (such as [jquery](http://api.jquery.com/)) that are included in HabitLab to make it easier to write interventions.

### Change opacity every second using jquery

This intervention changes the opacity of the page to a random value every second.

```javascript
var $ = require('jquery');

setInterval(function() {
  $('body').css('opacity', Math.random());
}, 1000);
```

### Show a Dialog using sweetalert2

Here is another example intervention (tested on youtube and buzzfeed) that shows a [sweetalert2](https://limonte.github.io/sweetalert2/) dialog

```javascript
var sweetalert = require_package('sweetalert2');

sweetalert({
  title: 'Hello World',
  text: 'This is a sample intervention'
})
```

Here, [`require_package`](require_package) is a shorthand that ensures the necessary css is injected, and uses [`require`](require) to use [sweetalert2](https://limonte.github.io/sweetalert2/), which is one of the [[libraries]] included in HabitLab.

### Displaying information about time spent on site today

This intervention will show an alert displaying how much time you spent on a site today.

```javascript
var sweetalert = require_package('sweetalert2');
var {get_seconds_spent_on_current_domain_today} = require('libs_common/time_spent_utils');

var seconds_spent = yield get_seconds_spent_on_current_domain_today();
sweetalert('You have spent ' + seconds_spent + ' seconds here today');
```

Here, `get_seconds_spent_on_current_domain_today` is a function provided by [`libs_common/time_spent_utils`](https://github.com/habitlab/habitlab/blob/master/src/libs_common/time_spent_utils.ls), which is one of the internal [[libraries]] that HabitLab provides. Because it is an [asynchronous function](async functions) that returns a `Promise`, we need to use `yield` when calling it.

### Insert a message into the page using jquery

This example uses jquery to insert a message "Hello world" into the page. The inserted message will be shown on the top-left corner of the page and will have a red background. Clicking on the message will show an alert.

```javascript
var $ = require('jquery');
var sweetalert = require_package('sweetalert2');

var mydiv = $('<div>').text('Hello world').css({
  'background-color': 'red',
  'color': 'white',
  'z-index': 9007199254740991,
  'position': 'fixed',
  'top': '0px',
  'left': '0px'
});

mydiv.click(function() {
  sweetalert('the message was clicked');
})

$('body').append(mydiv);
```

### Show a Button using paper-button

This intervention uses a [Polymer](https://www.polymer-project.org/1.0/) component ([`paper-button`](https://www.webcomponents.org/element/PolymerElements/paper-button)) to show a button in the top-left corner of the page. When clicked, the button will show an alert.

```javascript
require_component('paper-button');

var $ = require('jquery');
var sweetalert = require_package('sweetalert2');

var button = $('<paper-button>').text('Click me').css({
  'background-color': 'red',
  'color': 'white',
  'z-index': 9007199254740991,
  'position': 'fixed',
  'top': '0px',
  'left': '0px'
});

button.click(function() {
  sweetalert('button was clicked');
})

$('body').append(button);
```

Here, [`require_component`](require_component) allows us to use Polymer [[components]] (which are essentially custom HTML tags). The list of available components is at [[components]].

### Show a Button by defining your own Polymer component

This intervention is the same as the previous one. But this time we will implement it by defining a custom [Polymer](https://www.polymer-project.org/1.0/) component titled `my-button` and using it within the intervention.

```javascript
require_component('paper-button');

var $ = require('jquery');
var sweetalert = require_package('sweetalert2');

define_component(`
  <style>
    .redbutton {
      background-color: red;
      color: white;
      z-index: 9007199254740991;
      position: fixed;
      top: 0px;
      left: 0px;
    }
  </style>
  <template>
    <paper-button class="redbutton" on-click="button_clicked">Click me</paper-button>
  </template>
`, {
  is: 'my-button',
  button_clicked: function() {
    sweetalert('button was clicked');
  }
})

var custom_component = $('<my-button>');
$('body').append(custom_component);
```

Here, [`define_component`](define_component) is used for defining a custom Polymer component. It takes as first argument a string that describes the HTML (style and template) that the component should contain, and the second argument is an object with fields that define its name, properties, methods, and events.

### A Custom Polymer Component that Displays Seconds Elapsed

This is another example of defining a custom Polymer component, this one named `time-spent-counter-banner`. This intervention will display a counter displaying the number of seconds spent on the page with white text on a black background in the top-left corner:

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
      z-index: 9007199254740991;
    }
  </style>
  <template>
    <div class="white_on_black">
      <div>Hello you've been here for {{seconds_elapsed}} seconds</div>
    </div>
  </template>
`, {
  is: 'time-spent-counter-banner',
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

var custom_component = $('<time-spent-counter-banner>');
$('body').append(custom_component);
```

### A Custom Polymer Component that Displays Seconds Elapsed and shows the HabitLab logo and a close button

This is an enhancement of the previous intervention which displays the components [`habitlab-logo`](https://github.com/habitlab/habitlab/blob/master/src/components/habitlab-logo.html) and [`close-tab-button`](https://github.com/habitlab/habitlab/blob/master/src/components/close-tab-button.html) which are both [custom components built-in to HabitLab](components)

```javascript
require_component('habitlab-logo');
require_component('close-tab-button');

var $ = require('jquery');

define_component(`
  <style>
    .white_on_black {
      color: white;
      background-color: black;
      position: fixed;
      top: 0px;
      left: 0px;
      z-index: 9007199254740991;
      text-align: center;
      padding: 10px;
    }
  </style>
  <template>
    <div class="white_on_black">
      <div>Hello you've been here for {{seconds_elapsed}} seconds</div>
      <habitlab-logo></habitlab-logo>
      <br>
      <close-tab-button></close-tab-button>
    </div>
  </template>
`, {
  is: 'time-spent-counter-banner',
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

var custom_component = $('<time-spent-counter-banner>');
$('body').append(custom_component);
```

## Using external libraries

You can use external libraries using [`require_remote`](require_remote) [supported only in HabitLab version 1.0.85 and higher]

```javascript
var d3 = require_remote('https://d3js.org/d3.v4.min.js');
alert('imported d3 version ' + d3.version);
```

## More Examples

You can find the code for built-in interventions at [src/interventions](https://github.com/habitlab/habitlab/tree/master/src/interventions/)

# Adding new interventions to this page

To add new files to this page, upload files [here](https://www.dropbox.com/request/gqIpKLEHo8u64E8SZvlG) and view them [here](https://www.dropbox.com/sh/l1kfqfqdrwhowhz/AAAaelBVB29fxdvxpG3Jj7cca?dl=0)
