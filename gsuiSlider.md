## `.setValue( val<Number> )`
`mySlider.setValue( val );` is the equivalent of `inputElement.value = val;`. It will not fire the `onchange` or `oninput` callbacks.

## `.axe( axe<String> )`
`axe` can be `"x"` or `"y"`. It will change the axe of the slider, `"y"` for vertical and `"x"` for horizontal.  
By default it's horizontal.

## `.options( opt<Object> )`
By sending an object here, we can specify the `min`, `max`, `step` and `value` attributes of the InputElement.  
Specify a `value` will not fire the `onchange` or `oninput` callbacks.  
We can also specify another **non-standard** attribute : `startFrom` who will result by drawing a color bar on the slider's track who following the slider's button (see the [demo](https://codepen.io/mr21/pen/Rpqmdb)).  
If `startFrom` is outside `min/max` values, it will be set to the closest bound.

## `.oninput = function( val ) { ... }`
We can assign a Function to the `oninput` attribute, the behaviour is the same than the standard [`oninput`](https://developer.mozilla.org/en-US/docs/Web/Events/input) event. It will be fired after each mousemove modulo the `step`.

## `.onchange = function( val ) { ... }`
We can assign a Function to the `onchange` attribute, the behaviour is the same than the standard [`onchange`](https://developer.mozilla.org/en-US/docs/Web/Events/change), It will be fired when the user release the track button and if the value is different than before.
