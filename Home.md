### What is the GradientGenerator?

This is a tool I wrote before CSS gradients were supported by most browsers. Back in those days, if you wanted a gradient background, you had to fire up Photoshop and make it yourself. I wrote this tool as a way of programmatically generating a gradient image.

The PHP file is called directly, and it outputs an image with the proper HTML headers. This means you can do something like this:

    <div style="width:200px;background-image:url('/gradient.php?start=ff0000&end=ffff00&length=200')">Hello<br/>world!</div>

And get output like this:

![Example gradient](http://i.imgur.com/NBAnC9i.png)

## Further information

* [Configuration](https://github.com/kiprobinson/GradientGenerator/wiki/Configuration)
* [Parameters](https://github.com/kiprobinson/GradientGenerator/wiki/Parameters)