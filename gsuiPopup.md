## `.open( type, title, msg [, value] )`
This method will show a popup on front of everything. All the 4 arguments are `String` :
* `type` can be equal to `"info"`, `"warning"`, `"error"`, `"confirm"` or `"prompt"`.
* `title` is the text inside the popup's title.
* `msg` is what you want to say to your user (the popup's body).
* `value` is optional and used only if `type` equal `"prompt"`, it's the value inside the input.

## `.open( ... ).then( function( value ) { ... } )`
The `value` will be the exact same thing that you should receive with `alert()`, `confirm()` and `prompt()`. A Boolean for `confirm` and a String for `prompt` (or null if the `prompt` is canceled), and `undefined` for the rest.

## `.close()`
Force close the dialog. It will trigger the `then` returned by `.open( ... )` like if the *cancel* button was pressed.
