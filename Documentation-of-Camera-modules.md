# Camera module history

We initially experimented with the ov5647 camera module. There is a variant (https://www.amazon.com/dp/B07JPXBF3X) with a Fisheye lens that could have worked, but to get large FOV, we would have essentially a circular view of the world mapped onto a widescreen pixel layout (thus losing a big chunk of the pixels). 

Replacing the lens with a larger one (1.2 mm focal length) - https://www.digikey.com/en/products/detail/edatec/ED-LENS-M12-230130-12/20195783 - gives us the best possible situation - a nearly 180degree FOV in the horizontal plane cropping on the vertical axis.

Unfortunately, the ov5647 modules that we could find put the IR filter on the lens rather than the sensor. This means when we change the lens, we lose IR filtering and the color is distorted.

The best alternative seems to be the imx708 (https://www.amazon.com/dp/B0BZR6XL3Y). These give really clear image quality and work well with the 1.2 mm lenses.

Here is the Raspberry Pi page documenting the different camera modules (and sensors) - https://www.raspberrypi.com/documentation/accessories/camera.html#hardware-specification.