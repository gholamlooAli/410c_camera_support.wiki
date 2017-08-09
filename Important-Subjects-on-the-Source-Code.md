During the development I faced to a bunch of very intersting subjects that worth to mention.
 1- glTexImage2D() and glTexSubImage2D() are two commands to load a frame from cpu to gpu memory , these two are very expensive in time (it could take from 10 msec for small frame and up to 50 msec for large) and make it impossible for real time image processing.
**One of The solution** in the embedded system which share memory for cpu and gpu is to use zero copy method 

In zero copy method we don't copy the frame from mapped area and just make an EGLImage  using that area 
the code is like:
static EGLImageKHR create_image(unsigned w, unsigned h, unsigned offset, int myfd)
{
	unsigned stride = ALIGN(w, 32)*4;
	EGLImageKHR img;
	// Bind to extensions
	eglCreateImageKHR = (PFNEGLCREATEIMAGEKHRPROC) eglGetProcAddress("eglCreateImageKHR");
	eglDestroyImageKHR = (PFNEGLDESTROYIMAGEKHRPROC) eglGetProcAddress("eglDestroyImageKHR");
	glEGLImageTargetTexture2DOES = (PFNGLEGLIMAGETARGETTEXTURE2DOESPROC) 
        eglGetProcAddress("glEGLImageTargetTexture2DOES");
	  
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
	
}