`define_component` allows you to define your own custom [Polymer](https://www.polymer-project.org/1.0/) components for use in your intervention. It is a shorthand for `polymer_ext` defined in [`libs_frontend/polymer_utils`](https://github.com/habitlab/habitlab/blob/master/src/libs_frontend/polymer_utils.ls)

The first argument a string that describes the HTML (style and template) that the component should contain. This is equivalent to what would be inside `<dom-element>` for the [HTML of a Polymer component](https://www.polymer-project.org/1.0/start/first-element/step-2).

The second argument is an object with fields that define its name, properties, methods, and events. This is equivalent to what would be passed to the [Polymer function for declaring a Polymer component](https://www.polymer-project.org/1.0/start/first-element/step-4).

Note that if your element depends on other Polymer components (such as `paper-button`), then you will need to include them via [`require_component`](require_component) prior to the `define_component` call.

## Examples

### Show a counter

This intervention will display a counter displaying the number of seconds spent on the page with white text on a black background in the top-left corner.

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

### Show a counter (without define_component)

In the example above `define_component` is a shorthand for `require('enable-webcomponents-in-content-scripts');` followed by a call to `polymer_ext` defined in [`libs_frontend/polymer_utils`](https://github.com/habitlab/habitlab/blob/master/src/libs_frontend/polymer_utils.ls). So the example above can be rewritten without `define_component` as:

```javascript
require('enable-webcomponents-in-content-scripts');

var {polymer_ext} = require('libs_frontend/polymer_utils');

var $ = require('jquery');

polymer_ext(`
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

