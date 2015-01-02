# Brainstorming

## Immutable Global Object Spec

``` javascript
{ // Map
  HTMLElement : { // Map
    'attribute' : { // Object
      'model' : 0, // Number
      'animations' : [ // List
        { // Object
          'values' : [0, 0, 50, 60], // List
          'ease' : Function // Function
        },
      ]
    }
  }
}
```

## Animation Values Spec

| Index   | Definition        |
| -------:|:----------------- |
| 1       | Current Iteration |
| 2       | Start Value       |
| 3       | Change in Value   |
| 4       | Total Iterations  |

## Animation API Spec

``` javascript
// Module Initialization
Animar = require('animar')();

// The options object
var options = {
  start: Number|Function,
  destination: Number|Function,
  duration: Number,
  easing: String|Function
}

// Adding an Animation
// * `ease` can be either a function or a string name of a builtin preset
Animar.addAnimation(element: HTMLElement|Array, attribute: String|Array, options: Object);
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