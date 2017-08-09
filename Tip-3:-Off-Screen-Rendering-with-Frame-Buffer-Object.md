There are times that you don't want to render your frame to display and need to store it to another texture, in opengl this is a very basic task, all you need is to **make a texture and bind it to a frame buffer object** and in your code just bind
 it in rendering time.

In opengl the **default frame-buffer is 0 which means render to display** if you change it then it will be rendered in that buffer which has a texture.

In my app the Image Processing is divided in 2 step and in 2 separate fragment shader:

1- the first f.shader is responsible to read the yuv frame and convert it rgb frame and store it to another texture  

2- the second f.shader reads the rgb texture and does the image processing

**In the launch time of app if keyword -4 == 1** then the second f.shader is bypassed and only the conversion from yuv to rgb is done, other wise 2-step rendering is there.

the default is 2-step rendering