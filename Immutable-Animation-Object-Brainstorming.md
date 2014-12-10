# Brainstorming

## Immutable Global Object Spec

``` javascript
{
  HTMLElement : {
    'attribute' : {
      'style-name' : {
        'model' : 0,
        'animations' : (
          { 
            'values' : [0, 0, 50, 60],
            'easingFunction' : Function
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