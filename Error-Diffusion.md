If error diffusion is enabled, the generated gradients will use a process similar to error diffusion (though it is a little bit simpler). This improves gradual gradients, by eliminating color bands.

For example, look at this gradient from 0x888888 to 0x444444:

![Gradient from 0x888888 to 0x444444, with no dithering](http://imgur.com/BLdswqi.png)

You should be able to see vertical bands somewhere in that gradient. If not, it probably has to do with your monitor’s gamma settings or something. In any case, what I do to prevent this is keep a running sum of how far off each pixel is from its “true” color. When the absolute value of that sum is greater than 1, I adjust the color of the next pixel by one level in the appropriate direction to compensate. This gives a much smoother gradient:

![Gradient from 0x888888 to 0x444444, with dithering](http://imgur.com/BLdswqi.png)

This actually gives better results than Paint.NET and Paint Shop Pro. Here’s a close-up look at what that looks like, with pixel colors exaggerated:

![Close-up of gradient with dithering](http://imgur.com/N7p7Kgy.png)