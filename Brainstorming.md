# Brainstorming

## Animation State Object Spec

``` javascript
{ // Map
  HTMLElement : { // Map
    'attribute' : { // Object
      'model' : 0, // Number
      'animations' : [ // List
        { // Object
          'values' : [0, 0, 50, 60], // List
          'ease' : Function,
          'delay' : Number
        },
      ]
    }
  }
}
```

## Animation Values Spec

| Index   | Definition        |
| -------:|:----------------- |
| 0       | Current Iteration |
| 1       | Start Value       |
| 2       | Change in Value   |
| 3       | Total Iterations  |

## Animation API Spec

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
// * `ease` can be either a function or a string name of a builtin preset
Animar.addAnimation(element: HTMLElement|Array, attribute: String|Array, destination: Number|Function options: Object);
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

* Animation Chaining (can either explicitly implement or achieve using promises)
* Pause, Resume, Cancel, and Skip global functions
* Elastic Easing Functions
* Hardware Acceleration Option
* Timescale Adjustment Option/Method