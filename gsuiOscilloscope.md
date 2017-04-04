## `.setResolution( width<Number>, height<Number> )`
This method will call `canvas.width = width; canvas.height = height;`. It will impact the quality, to have the best quality we need to keep the resolution synced with the canvas dimension with [`getBoundingClientRect`](https://developer.mozilla.org/en-US/docs/Web/API/Element/getBoundingClientRect).  
Calling `setResolution` will not fire another `draw`.

## `.setPinch( pinch<Number> )`
`pinch` is a Number between `0` and `1`. It will pinch the extremities of the curve to add a nice round effect.  
By default the value is `0` (disabled).

## `.draw( data<Uint8Array> )`
Draw on the canvas a curve representing the current waveform of the audio.
`data` has to be created with [`getByteTimeDomainData`](https://developer.mozilla.org/en-US/docs/Web/API/AnalyserNode/getByteTimeDomainData).

## `.clear()`
Clear the canvas by calling `clearRect`.
