## During the development I faced to a bunch of very intersting subjects that worth to mention.
 
1- **glTexImage2D() and glTexSubImage2D()** are two commands to load a frame from cpu to gpu memory , **these two are very expensive in time consuming** (it could take from 10 msec for small frame and up to 50 msec for large) and make it impossible for real time image processing.

**One of The solution** in the embedded system which share memory for cpu and gpu is to use **zero copy method** 

In zero copy method we don't copy the frame from mapped area and just make an EGLImage  using that area 

The code could be something likethis:

	unsigned stride = ALIGN(w, 32)*4;
	
        EGLImageKHR img;
	  
	EGLint attr[] = {
		EGL_WIDTH, w,
		EGL_HEIGHT, h,
		//EGL_LINUX_DRM_FOURCC_EXT, DRM_FORMAT_YUYV,
		EGL_LINUX_DRM_FOURCC_EXT, DRM_FORMAT_ARGB8888,
		EGL_DMA_BUF_PLANE0_FD_EXT, myfd,
		EGL_DMA_BUF_PLANE0_OFFSET_EXT, offset,
		EGL_DMA_BUF_PLANE0_PITCH_EXT, stride,
		EGL_NONE
	};
	return  eglCreateImageKHR(eglGetCurrentDisplay(), EGL_NO_CONTEXT, EGL_LINUX_DMA_BUF_EXT, (EGLClientBuffer)NULL, attr);
	
## NOTE:

To use this method we need a DMA BUFFER fd (FILE DESCRIPTOR) that shows the location of the memory mapped area for every frame buffer (needs several cup of coffee and hours of reading and may be scratching head , a little bit fun, as always there is no free lunch :(

there is a github egl_dma_buf hosted by Rob clark which I used to understand it , might help you too.

### There was a big improvement when I used EGLImage you can see it yourself:
In the launch time if you Enter the **keyword -e 1** the app uses glTexSubImage2D() and copies every frame to gpu memory
anything else it uses EGLImage texture

**note:** while running in the terminal window you can see the number of frame rendered per second