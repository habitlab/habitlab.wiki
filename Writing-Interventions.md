You can write new interventions within HabitLab by visiting the [intervention-editor](http://habitlab.github.io/to?tag=intervention-editor)

You can find the code for built-in interventions at [src/interventions](https://github.com/habitlab/habitlab/tree/master/src/interventions/)

# Examples

## JavaScript

### Change Background Color

Here is an example (for youtube) that will turn the background red

```javascript
var $ = require('jquery');
$('body').css('background-color', 'red');
```

### Show a Dialog

Here is another example intervention (tested on youtube and buzzfeed) that shows a sweetalert dialog

```javascript
var swal = require_package('sweetalert2');

swal({
  title: 'Hello World',
  text: 'This is a sample intervention'
})
```

Here, `require_package` is a shorthand that ensures the necessary css is injected, and requires the NPM package. It is equivalent to a require statement and a require_css statement:

```javascript
var swal = require('sweetalert2');
require_css('bower_components/sweetalert2/dist/sweetalert2.css');

swal({
  title: 'Hello World',
  text: 'This is a sample intervention'
});
```

And `require_css` in turn is a shorthand for `load_css_file` (which is an asynchronous function that returns a promise)

```javascript
var swal = require('sweetalert2');
var {load_css_file} = require('libs_common/content_script_utils');

load_css_file('bower_components/sweetalert2/dist/sweetalert2.css').then(function() {
  swal({
    title: 'Hello World',
    text: 'This is a sample intervention'
  });
});
```

We can use the `co` package and generator functions to write asynchronous code in a synchronous style:

```livescript
var swal = require('sweetalert2')
var co = require('co')
var {load_css_file} = require('libs_common/content_script_utils')

co(function*() {
  yield load_css_file('bower_components/sweetalert2/dist/sweetalert2.css');
  swal({
    title: 'Hello World',
    text: 'This is a sample intervention'
  });
});
```

### Make the User Wait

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

Here, `require_component` is a shorthand for `require('enable-webcomponents-in-content-scripts')` followed by a require statement:

```javascript
require('enable-webcomponents-in-content-scripts')
require('components/interstitial-screen.deps')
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

### Declaring Custom Polymer Components in Interventions

Here is an example where we declare a custom component in Polymer and use it within the intervention:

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

# Adding new interventions to this page

To add new files to this page, upload files [here](https://www.dropbox.com/request/gqIpKLEHo8u64E8SZvlG) and view them [here](https://www.dropbox.com/sh/l1kfqfqdrwhowhz/AAAaelBVB29fxdvxpG3Jj7cca?dl=0)
