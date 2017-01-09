# *gs-ui-components*'s documentation

## gsuiPopup

###### Methods :

* `.open( type, title, msg [, value] )`  
  * `type` can be equal to `"info"`, `"warning"`, `"error"`, `"confirm"` or `"prompt"`.
  * `title` is the text inside the popup's title.
  * `msg` is what you want to say to your user (the popup's body).
  * `value` is optional and used only if `type` equal `"prompt"`, it's the value inside the input.
* `.open( ... ).then( function( value ) { ... } )`  
  The `value` will be the exact same thing that you should receive with `alert()`, `confirm()` and `prompt()`. A boolean for `confirm` and a string for `prompt` (or null if the `prompt` is canceled), and `undefined` for the rest.
* `.close()`  
  Force close the dialog. It will trigger the `then` returned by `.open( ... )` like if it was cancelled.

###### Example :

``` javascript

// The popup's HTML has to be ready in the document
var gsuiPopupElement = document.querySelector( ".gsuiPopup" );

// Create a new instance by passing the root element
var gsuiPopupInstance = new gsuiPopup( gsuiPopupElement );

// Open a dialog box similar to `window.prompt( "msg", "value" )`
gsuiPopupInstance.open( "prompt", "Yooo !", "What's your name ?" )

    // The return value is asynchronous
    .then( function( name ) {
        console.log( "Hi " + name + ", nice to meet you :)" );
    } );

// 30 seconds after, we decide to force close the dialog
setTimeout( function() {

    // This call will trigger the `then` above with the
    // cancel value (null in that case).
    gsuiPopupInstance.close();
}, 30 * 1000 );
```

===
