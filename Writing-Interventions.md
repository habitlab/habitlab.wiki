You can write new interventions within HabitLab by visiting the [intervention-editor](http://habitlab.github.io/to?tag=intervention-editor)

You can find the code for built-in interventions at [src/interventions](https://github.com/habitlab/habitlab/tree/master/src/interventions/)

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

### Make the User Wait using a Polymer component

Here is another example intervention (tested on youtube and buzzfeed) that make the user wait before going to the page

```javascript
require_component('interstitial-screen')
const $ = require('jquery')

var interst_screen = $('<interstitial-screen>')
interst_screen.addClass('interst_screen')
var buttonText = 'Continue to Foo'

interst_screen.attr('btn-txt', buttonText)

var buttonText2 = 'Close Foo'
interst_screen.attr('btn-txt2', buttonText2)
var secondsLeft = 60
var messageString = 'Loading...';
secondsLeft--
interst_screen.attr('title-text', messageString)
interst_screen[0].hideButton();
interst_screen[0].showProgress();
interst_screen.attr('intervention', intervention.name)
var value_counter = 0;

var countdown = setInterval(function() {
  interst_screen[0].incrementProgress();
  value_counter++;
  if (value_counter >= 100) {
    clearInterval(countdown)
    interst_screen.attr('title-text', 'Foo is available, if you really want to visit.')
    interst_screen[0].showButton();
  }
}, 50)

$(document.body).append(interst_screen)

document.body.addEventListener('disable_intervention', () => {
  $('.interst_screen').remove();
});


window.debugeval = x => eval(x);
```

Here, [`require_component`](require_component) allows us to use custom [Polymer components](https://www.polymer-project.org/1.0/) (which are essentially custom HTML tags). It is a shorthand for `require('enable-webcomponents-in-content-scripts')` followed by a [`require`](require) statement.

### Declaring Custom Polymer Components in Interventions

Here is an example where we declare a custom component in [Polymer](https://www.polymer-project.org/1.0/) and use it within the intervention:

```javascript
require('enable-webcomponents-in-content-scripts')

var {polymer_ext} = require('libs_frontend/polymer_utils');
var $ = require('jquery');

polymer_ext(`
  <style>
    .white_on_black {
      color: white;
      background-color: red;
      position: fixed;
      top: 0px;
      left: 0px;
      height: 30px;
      z-index: 99999999;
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

## More Examples

You can find the code for built-in interventions at [src/interventions](https://github.com/habitlab/habitlab/tree/master/src/interventions/)

# Adding new interventions to this page

To add new files to this page, upload files [here](https://www.dropbox.com/request/gqIpKLEHo8u64E8SZvlG) and view them [here](https://www.dropbox.com/sh/l1kfqfqdrwhowhz/AAAaelBVB29fxdvxpG3Jj7cca?dl=0)
