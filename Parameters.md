Configuration parameters are set via query string parameters.

### start

**Required**. The color at the start of the gradient.  Specified as a 3-, 6-, or 8-digit hexadecimal string. The two most-significant-digits specify the 7-bit alpha channel, from `00` (opaque) to `7f` (transparent).

### end

**Required**. The color at the end of the gradient. Specified as a 3-, 6-, or 8-digit hexadecimal string. The two most-significant-digits specify the 7-bit alpha channel, from `00` (opaque) to `7f` (transparent).

### length

**Required**. The length of this gradient, in pixels.

### angle

**Optional**. The angle of the gradient, in degrees. An integer from `0` to `360`, inclusive. A value of `0` indicates a gradient from left to right; `90` indicates a gradient from top to bottom. This is backwards from trigonometry, because the y-axis in an image points downward. For shorthand, this can be `h` for horizontal (`0`), or `v` for vertical (`90`).

Defaults to `0` (horizontal).

### extend

**Optional**. A boolean flag, indicating whether or not the gradient image should be extended in order to include the entire image. Only applies if angle is some kind of diagonal (i.e. not `0`, `90`, `180`, or `270`).

Here is an example of a gradient with extend=`0` (false):

![Example of gradient with extend=0](http://imgur.com/9E5sI9S.png)

And here is an example of the same gradient with extend=`1` (true):

![Example of gradient with extend=1](http://imgur.com/mImBE0v.png)