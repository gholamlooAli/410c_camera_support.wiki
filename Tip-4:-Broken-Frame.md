In the journey of this app I observed some times the frame on the screen is broken like half of frame belongs to one picture and another half to another one so I called it Broken Frame (make sense!? right).

but more important than name was the reason, after few hours of struggling and debugging I noticed that this problem related to Queuing and dequeuing v4l2 buffer.

In the capture process with v4l2 first you request a number of buffer (mine is 8) then queue them means we give those buffer to v4l2 to fill them, once those buffer are filled by data are dequeued by v4l2 means ready to be used by application.
 then application reads buffer and queue them again and so on.

It looks like this problem happens when all the buffer are filled and not read and processed by app yet .
this only happens in the zero memory copy and during the rendering time, I solved this problem with eliminating the frame every time that application sense there is no empty buffer. (if VIDIOC_DQBUF time is less than a certain time that frame is eliminated)    

**result:** In the **zero memory copy** method the **programmer** is responsible to some how guarantee **that v4l2 and gpu are not accessing same buffer at the same time**