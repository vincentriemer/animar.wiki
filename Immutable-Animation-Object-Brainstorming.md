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