# Colorspace Manipulation for Video Source.

Starting from update VidGear `version-0.14.0`, the `CamGear` and `PiGear` Classes(*works on common `VideoGear` Class too*) now **supports On-the-fly Video Source ColorSpace Conversion.** This is controlled by the ***`colorspace` attribute of the respective classes and a universal `color_space` variable for direct manipulation.***

&nbsp; 

## Supported colorspace:

Any conversion from default video source colorspace (i.e. BGR in case of OpenCV) to any other colorspace and vice-versa(*use `None` to revert*) is possible. See below table for **conversions for default BGR colorspace source**. 

----

### Important Note :bulb: 
 
* **`color_space = None`** means that colorspace is set to default colorspace (_i.e BGR in case of OpenCV_)
* **Warning :warning:**: Incorrect colorspace value will change to `color_space = None` (i.e revert to default colorspace)

----

### Supported Conversions for (default BGR-colorspace) Video source:

| Supported Conversions Values | Description |
|:----:|:----:| 
| COLOR_BGR2BGRA     | BGR to BGRA |
| COLOR_BGR2RGBA     | BGR to RGBA |
| COLOR_BGR2RGB      | BGR to RGB backward conversions to RGB/BGR |
| COLOR_BGR2GRAY     | BGR to GRAY |
| COLOR_BGR2BGR565   | BGR to BGR565 |
| COLOR_BGR2BGR555   | BGR to BGR555 |
| COLOR_BGR2XYZ      | BGR to CIE XYZ |
| COLOR_BGR2YCrCb    | BGR to luma-chroma (aka YCC) |
| COLOR_BGR2HSV      | BGR to HSV (hue saturation value) |
| COLOR_BGR2Lab      | BGR to CIE Lab |
| COLOR_BGR2Luv      | BGR to CIE Luv |
| COLOR_BGR2HLS      | BGR to HLS (hue lightness saturation) |
| COLOR_BGR2HSV_FULL | BGR to HSV_FULL |
| COLOR_BGR2HLS_FULL | BGR to HLS_FULL |
| COLOR_BGR2YUV      | BGR to YUV |
| COLOR_BGR2YUV_I420 | BGR to YUV 4:2:0 family |
| COLOR_BGR2YUV_IYUV | BGR to IYUV |
| COLOR_BGR2YUV_YV12 | BGR to YUV_YV12 |
| None | Back to default colorspace i.e. BGR |

&nbsp; 

## Basic Usage: :hammer: 

A basic example of **`colorspace`** parameter and **`color_space`** for direct manipulation in `CamGear` Class(_similiar usage in `PiGear` & `VideoGear` Class_) is as follows:

_In this code, we want to display grayscale video when `w` key is pressed, and display LAB (a.k.a CieLAB) colorspace when `e` key is pressed, finally default colorspace when `s` key is pressed and quit when `q` key is pressed._

```python
# import libraries
from vidgear.gears import CamGear
import cv2

#Open video stream on first index(i.e. 0) device and change its colorspace to `HSV`.
stream = CamGear(source=0, colorspace = 'COLOR_BGR2HSV', time_delay=1, logging=True).start()

one_time_flag = True #checks if a piece of code runs only one time

# infinite loop
while True:
	
	frame = stream.read()
	# read HSV frames

	# check if frame is None
	if frame is None:
		#if True break the infinite loop
		break
	
	# do something with HSV frame here
	
	cv2.imshow("Output Frame", frame)
	# Show output window

	key = cv2.waitKey(1) & 0xFF

        #check for 'w' key-press and one_time_flag
        if key == ord("w") and one_time_flag:
               #directly change colorspace at any instant
               stream.color_space = cv2.COLOR_BGR2GRAY #Now colorspace is GRAY
              
        #check for 'e' key-press and one_time_flag
        if key == ord("e") and not one_time_flag:
               stream.color_space = cv2.COLOR_BGR2LAB  #Now colorspace is CieLAB
       
        #check for 's' key-press and one_time_flag
        if key == ord("s") and not one_time_flag:
               stream.color_space = None #Now colorspace is default(ie BGR)

        #do something with GRAY frame here
	# check for 'q' key-press
	if key == ord("q"):
		#if 'q' key-pressed break out
		break

cv2.destroyAllWindows()
# close output window

stream.stop()
# safely close video stream.
```

&nbsp;
