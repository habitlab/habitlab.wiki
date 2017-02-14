`require_component` is a shorthand for requiring [Polymer](https://www.polymer-project.org/1.0/) components. It is equivalent to `require('enable-webcomponents-in-content-scripts')` followed by a [`require`](require) statement:

## Example

Here is an example intervention (tested on youtube and buzzfeed) that makes the user wait before going to the page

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

Here, [`require_component`](require_component) is a shorthand for `require('enable-webcomponents-in-content-scripts')` followed by a require statement:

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
