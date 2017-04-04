## `.clear()`
Clear the canvas by calling `clearRect`.

## `.draw( Uint8Array )`
Draw on the canvas (with multiple different color `fillRect`) the audio frequencies given by the `Uint8Array`.  
The `Uint8Array` attribute has to be created with [`getByteFrequencyData`](https://developer.mozilla.org/en-US/docs/Web/API/AnalyserNode/getByteFrequencyData).