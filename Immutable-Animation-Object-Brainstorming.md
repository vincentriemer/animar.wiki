# Immutable Animation Object Brainstorming

``` javascript
{
  HTMLElement : {
    'attribute' : {
      'style-name' : {
        'model' : 0,
        'animations' : [
          0,  // current iteration
          0,  // start value
          50, // change in value
          60, // total iterations
        ],
        'easingFunction' : Function
      }
    }
  }
}
```