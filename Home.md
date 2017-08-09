# GPU Accelerated Image Processing with Dragon Board!
## Introduction:
It's a while that I'm evaluating the dragon board 410c for a computer vision application so I developed this source code originally forked from D3 Engineering website to test the csi camera on the db410c.
the board has been tested in 2 mode:
1- direct dump mode
2- nv12 format mode
In this journey I have encountered different subject that I'm trying to share which might help anybody who wants to use this
board.   

## First thing first:
In this project I used the debian release 17.06 build #252 ,as it's mentioned in the 96boards website in the debian image 
the camera is disabled and all I had to do was to make a small correction on the Device Tree File (enable camera) and re complile and rebuild the image . (every step is clearly in the 96boards web site . piece of cake :) ).
Forgot to say I used 2 camera board one from D3 and another from AIStar vision, both working fine and did not notice any problem.
