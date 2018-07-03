This page is still under construction.

You can write new interventions within HabitLab by visiting the [intervention editor](http://habitlab.github.io/to?tag=intervention-editor) (you need to [install HabitLab](https://habitlab.stanford.edu/chrome) first)

You can find the code for built-in interventions at [src/interventions](https://github.com/habitlab/habitlab/tree/master/src/interventions/) and see interventions others have shared at [[Share Interventions]]

## Examples

Interventions are written in JavaScript. You can find tutorials which teach you JavaScript and web development [here](Technologies).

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

This is the same as the intervention above, but implemented with [jquery](http://api.jquery.com/).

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

Here, the intervention uses [`require`](require) to use [sweetalert2](https://limonte.github.io/sweetalert2/), which is one of many [[libraries]].

### Displaying information about time spent on site today

This intervention will show an alert displaying how much time you spent on a site today.

```javascript
var sweetalert = require_package('sweetalert2');
var {get_seconds_spent_on_current_domain_today} = require('libs_common/time_spent_utils');

var seconds_spent = await get_seconds_spent_on_current_domain_today();
sweetalert('You have spent ' + seconds_spent + ' seconds here today');
```

Here, `get_seconds_spent_on_current_domain_today` is a function provided by [`libs_common/time_spent_utils`](https://github.com/habitlab/habitlab/blob/master/src/libs_common/time_spent_utils.ls), which is one of the internal [[libraries]] that HabitLab provides. Because it is an [asynchronous function](async-functions) that returns a `Promise`, we need to use `await` when calling it.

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


### Show a Button by defining your own React content
This time we will implement the intervention by defining a custom [React](https://reactjs.org/) element and using it within the intervention.

```jsx
var $ = require('jquery');
var sweetalert = require('sweetalert2');
var React = require('react');
var ReactDOM = require('react-dom');

const divStyle = {
  'backgroundColor': 'red',
  'color': 'white',
  'zIndex': 9007199254740991,
  'position': 'fixed',
  'top': '0px',
  'left': '0px'
};

function clickButton() {
  sweetalert('button was clicked');
}

var buttonComponent = <div style={divStyle} onClick={clickButton}>Click Me!</div>;

$('body').append("<div id=\"root\"></div>");

ReactDOM.render(
  buttonComponent, 
  document.getElementById('root')
);
```

### A Custom React Component that Displays Seconds Elapsed

This is another example of defining a custom React component, this one named `Timer`. This intervention will display a counter displaying the number of seconds spent on the page with white text on a black background in the top-left corner:

```jsx
var $ = require('jquery');
var React = require('react');
var ReactDOM = require('react-dom');

const divStyle = {
  'backgroundColor': 'black',
  'color': 'white',
  'zIndex': 9007199254740991,
  'position': 'fixed',
  'top': '0px',
  'left': '0px'
};

$('body').append("<div id=\"root\"></div>");

class Timer extends React.Component {
          constructor(props) {
            super(props);
            this.state = { seconds: 0 };
          }

          tick() {
            this.setState(prevState => ({
              seconds: prevState.seconds + 1
            }));
          }

          componentDidMount() {
            this.interval = setInterval(() => this.tick(), 1000);
          }

          componentWillUnmount() {
            clearInterval(this.interval);
          }

          render() {
            return (
              <div style={divStyle}>
                Seconds: {this.state.seconds}
              </div>
            );
          }
        }

 ReactDOM.render(<Timer />, document.getElementById('root'));
```

### A Custom React Component that Displays Seconds Elapsed and shows the HabitLab logo and a close button

This is an enhancement of the previous intervention which displays the components [`habitlab-logo`](https://github.com/habitlab/habitlab/blob/master/src/components/habitlab-logo.html) and [`close-tab-button`](https://github.com/habitlab/habitlab/blob/master/src/components/close-tab-button.html) which are both [custom components built-in to HabitLab](components). They are polymer components, so certain functions of polymer components may not work when used inside of a react component. 

```jsx
var $ = require('jquery');
var React = require('react');
var ReactDOM = require('react-dom');
require_component('habitlab-logo-v2');
require_component('close-tab-button');

const divStyle = {
  'backgroundColor': 'black',
  'color': 'white',
  'zIndex': 9007199254740991,
  'position': 'fixed',
  'top': '0px',
  'left': '0px'
};

$('body').append("<div id=\"root\"></div>");

class Timer extends React.Component {
          constructor(props) {
            super(props);
            this.state = { seconds: 0 };
          }

          tick() {
            this.setState(prevState => ({
              seconds: prevState.seconds + 1
            }));
          }

          componentDidMount() {
            this.interval = setInterval(() => this.tick(), 1000);
          }

          componentWillUnmount() {
            clearInterval(this.interval);
          }

          render() {
            return (
              <div style={divStyle}>
                <div>You've been here {this.state.seconds} seconds</div>
                <habitlab-logo-v2></habitlab-logo-v2>
                <br/>
                <close-tab-button></close-tab-button>
              </div>
              
            );
          }
        }

 ReactDOM.render(<Timer />, document.getElementById('root'));
```


## More Examples

You can find the code for built-in interventions at [src/interventions](https://github.com/habitlab/habitlab/tree/master/src/interventions/)

# Share Interventions

[[Share Interventions]]