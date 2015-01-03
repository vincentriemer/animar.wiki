# Spec Brainstorming

## Animation State Object

``` javascript
{ // Map
  HTMLElement : { // Map
    'attribute' : { // Object
      'model' : 0, // Number
      'animations' : [ // List
        { // Object
          'delay': Number,
          'currentIteration': Number,
          'startValue': Number,
          'changeInValue': Number,
          'totalIterations': Number,
          'ease' : Function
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
  start: Number|Function,
  duration: Number,
  delay: Number,
  loop: Boolean,
  easing: String|Function,
  damping: Number  // for elastic easing functions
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

* Animation Chaining (and/then)
* Pause, Resume, Cancel, and Skip global functions
* Elastic Easing Functions
* Hardware Acceleration Option
* Timescale Adjustment Option/Method
* Responsive Animations