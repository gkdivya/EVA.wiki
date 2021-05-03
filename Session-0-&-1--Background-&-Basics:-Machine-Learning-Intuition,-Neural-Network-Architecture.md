#### Colors don't play a signification role

We don't need a lot of color to process or visualize color. Neural networks are color blind, colors are not important for object recognition or object detection, as colors don't tell a lot of information. It's mostly edges, gradients, curves and features that play a key role in identifying the objects.

Few things to note:
* Feature is not a channel. 
* Kernel is not visible. 
* Kernels are always in odd numbers.
* kernel can be thought of as a function along with the activation function, it is a set of 9 numbers which we use to multiply the neuron and create new kind of neurons after activating them. Kernels have nothing to do with neurons, when we turn the computer off all the channels are going to be destroyed, but the kernels are going to be saved on the computer. Kernel is the weight we are going to train and get better feature detector out of the channels
* RGB- we don't see colors. RYB - we see color sensitivity.

Images are normally represented with three channel RGB, however we can also have a image represented with a fourth channel i.e alpha channel or depth channel:
* Alpha channel [RGBA] talks about what is the transparency of the pixel on top of which it is. Alpha channel determines how transparent the pixel should be.
for instance consider this red pixel [255, 0, 0 , 0.5], the fourth channel (alpha channel) indicates the transparency level (i.e 50% transparency in this case) 

* Depth channel, is specified as RGBD, where d indicates depth of an image i.e each pixel relates to a distance between the image plane and the corresponding object in rgb image

### Receptive Field

Receptive field is the field of view that would be covered in a image, i.e how much of the pixel in the first image a pixel has seen. If we convolve on 7x7 image 3 times we get 1x1, so the final layer's or channel's pixel would have seen every pixel in the first image. So the receptive field is basically how much area of the image can we see in the last layer. The last layer should have see the entire whole image or most of the image, if that's true then the network can do a much better prediction, in the above case the receptive field is 7x7 

### Filters
[Image Filter Playground](https://setosa.io/ev/image-kernels/) can be explored to understand how filters can be used to extract features from images

### Important Links:

[Convolution Playground](http://scs.ryerson.ca/~aharley/vis/conv/flat.html) <br/>
[Neural Networks](https://youtu.be/aircAruvnKk)


