# Spec Brainstorming

## Animation State Object

``` javascript
{ // Map
  HTMLElement : { // Map
    'attribute' : { // Object
      'model' : 0, // Number
      'animations' : [ // List
        { // Object
          'currentIteration': Number,
          'startValue': Number,
          'changeInValue': Number,
          'totalIterations': Number,
          'easingFunction' : Function,
          'loop' : Boolean
        },
      ]
    }
  }
}
```

## Animation API

``` javascript
// Module Initialization
Animar = require('animar')();

// The options object
var options = {  // all parameters here (including the object itself) are optional
  start: Number|Function, // default: queried from DOM
  duration: Number, // default: 60 frames (1 second)
  delay: Number, // default: 0
  loop: Boolean, // default: false
  easing: String|Function, // default: "linear"
  damping: Number  // for elastic easing functions | default: 0.9
}

// Adding an Animation
Animar.add(element: HTMLElement|Array, attribute: String|Array, destination: Number|Function options: Object);
```

## Animatable Parameters

### Currently Supports

* TranslateX
* TranslateY
* ScaleX
* ScaleY
* Rotate
* Opacity

### In-Developement/Under Consideration

* TranslateZ
* Scale
* ScaleZ
* RotateX
* RotateY
* RotateZ
* Perspective

## Features to be Implemented

* ~~Animation Chaining (and/then)~~
* Pause, Resume, Cancel, and Skip global functions
* Elastic Easing Functions
* Hardware Acceleration Option
* Timescale Adjustment Option/Method
* Responsive Animations
* ~~Looping~~