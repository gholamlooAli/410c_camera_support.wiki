Texture Bleeding is a phenomena that happens on the edge of objects in the rendering time and make the edges like zigzag, 
this happens when you have texture down-sampling or up-sampling means the texture dimension is bigger than display (view) dimension or smaller respectively.
the reason is the way of calculation of texture coordinate in opengl and if I want to explain it in one sentence:
there is an offset between the center of tex_coordinate and the center of a pixel in the frame (if you are confused it's a good time to search for Texture Bleeding)

In my app this is solved with considering the ratio of texture width to display width in the fragment shader  