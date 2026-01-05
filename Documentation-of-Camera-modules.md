# Camera module history

We experimented with the ov5647 camera module. Unfortunately, the ones easily available on Aamzon put the IR filter on the lens rather than the sensor. This makes changing the lens more challenging. There is a variant with a Fisheye lens that could have worked, but to get large FOV, we would have essentially a circular view of the world mapped onto a widescreen pixel layout (thus losing a big chunk of the pixels). 

Using the imx708 with the 1.2 mm lens seems to give the best possible situation - a nearly 180degree FOV in the horizontal plane cropping on the vertical axis.

Here is the Raspberry Pi page documenting the different camera modules (and sensors) - https://www.raspberrypi.com/documentation/accessories/camera.html#hardware-specification.