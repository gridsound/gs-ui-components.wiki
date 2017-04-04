## `.setResolution( w<Number>, h<Number> )`
This method will call `svg.setAttribute( "viewBox", "0 0 " + w + " " + h );`.   
Calling `setResolution` will not fire another `draw`.

## `.draw( left<Float32Array>, right<Float32Array>, bufferDuration<Number>, offset<Number>, duration<Number> )`


## `.clear()`
Clear the SVG by removing the `points` attribute of the `<polygon>` SVG element.
