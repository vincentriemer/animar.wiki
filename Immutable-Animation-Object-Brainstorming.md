# Brainstorming

## Immutable Global Object Spec

``` javascript
{ // Map
  HTMLElement : { // Map
    'attribute' : { // Map
      'style-name' : { // Map
        'model' : 0, // Number
        'animations' : ( // Set
          { // Map
            'values' : [0, 0, 50, 60], // List
            'easingFunction' : Function // Function
          }
        ),
      }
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
Animar = require('animar')({ dev: true }); // dev option will enable more descriptive errors and console logging (see 'Logging Brainstorming' below)

// Adding an Animation
// * `ease` can be either a function or a string name of a builtin preset
Animar.addAnimation(element, attribute, destination, duration, ease);
```

## Logging Brainstorming

 - [LogLevel](http://pimterry.github.io/loglevel/): This seems nice and minimal