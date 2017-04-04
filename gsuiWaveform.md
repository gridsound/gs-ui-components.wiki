## `.setResolution( w<Number>, h<Number> )`
This method will call `svg.setAttribute( "viewBox", "0 0 " + w + " " + h );`.   
Calling `setResolution` will not fire another `draw`.

## `.draw( left<Float32Array>, right<Float32Array>, bufferDuration<Number>, offset<Number>, duration<Number> )`
`left` and `right` are the audioData of the two different channels (left and right) extracted from an AudioBuffer with [`getChannelData`](https://developer.mozilla.org/en-US/docs/Web/API/AudioBuffer/getChannelData).  
`bufferDuration` is the total duration (in second) of the AudioBuffer.  
`offset` and `duration` delimite a specific portion of the buffer to draw (like the [`start`](https://developer.mozilla.org/en-US/docs/Web/API/AudioBufferSourceNode/start) method).

## `.clear()`
Clear the SVG by removing the `points` attribute of the `<polygon>` SVG element.
