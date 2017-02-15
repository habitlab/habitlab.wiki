`require_component` is a shorthand for requiring [Polymer](https://www.polymer-project.org/1.0/) components. It is equivalent to `require('enable-webcomponents-in-content-scripts')` followed by a [`require`](require) statement:

## Examples

### Show a Button using paper-button

This intervention uses a [Polymer](https://www.polymer-project.org/1.0/) component ([`paper-button`](https://www.webcomponents.org/element/PolymerElements/paper-button)) to show a button in the top-left corner of the page. When clicked, the button will show an alert.

```javascript
require_component('paper-button');

var $ = require('jquery');

var button = $('<paper-button>').text('Click me').css({
  'background-color': 'red',
  'color': 'white',
  'z-index': Number.MAX_SAFE_INTEGER,
  'position': 'fixed',
  'top': '0px',
  'left': '0px'
});

button.click(function() {
  alert('button was clicked');
})

$('body').append(button);
```

### Show a Button using paper-button (without require_component)

In the previous example, [`require_component`](require_component) is a shorthand for `require('enable-webcomponents-in-content-scripts')` followed by a require statement. The equivalent code written without `require_component` is below:

```javascript
require('enable-webcomponents-in-content-scripts')
require('bower_components/paper-button/paper-button.deps')

var $ = require('jquery');

var button = $('<paper-button>').text('Click me').css({
  'background-color': 'red',
  'color': 'white',
  'z-index': Number.MAX_SAFE_INTEGER,
  'position': 'fixed',
  'top': '0px',
  'left': '0px'
});

button.click(function() {
  alert('button was clicked');
})

$('body').append(button);
```

### Make the user wait with a built-in custom component

Here is an example intervention (tested on youtube and buzzfeed) that makes the user wait before going to the page. It uses a custom polymer component built into HabitLab called [`interstitial-screen`](https://github.com/habitlab/habitlab/blob/master/src/components/interstitial-screen.html)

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

## Available Components

See [bower_components](https://github.com/habitlab/habitlab/tree/master/src/bower_components) for a list of Polymer components that are available for use in your interventions (the ones you want to use will most likely start with `paper-` and are documented under [paper-elements](https://elements.polymer-project.org/browse?package=paper-elements)), and [components](https://github.com/habitlab/habitlab/tree/master/src/components) for custom Polymer components which are built into HabitLab
