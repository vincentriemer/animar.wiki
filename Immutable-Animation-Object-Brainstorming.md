# Brainstorming

## Immutable Global Object

``` javascript
{
  HTMLElement : {
    'attribute' : {
      'style-name' : {
        'model' : 0,
        'animations' : (
          [0, 0, 50, 60],
          [10, 0, 130, 120]
        ),
        'easingFunction' : Function
      }
    }
  }
}
```

## Animation List Spec

| Index   | Definition        |
| -------:|:----------------- |
| 1       | Current Iteration |
| 2       | Start Value       |
| 3       | Change in Value   |
| 4       | Total Iterations  |