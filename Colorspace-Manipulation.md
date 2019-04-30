# Colorspace Manipulation

Starting from update VidGear `version-0.14.0`, the `CamGear` and `PiGear` Classes(*works on common `VideoGear` Class too*) now **supports On-the-fly Video Stream ColorSpace Conversion.** This is controlled by the **`colorspace`** attribute of the respective classes and **`color_space`** variable for direct manipulation. 

&nbsp; 

## Basic Usage: :hammer: 

A basic example of **`colorspace`** parameter and **`color_space`** for direct manipulation in `CamGear` Class(_similiar usage in `PiGear` & `VideoGear` Class_) is as follows:

----

**Note: :bulb: `stream.color_space = None` means now colorspace is set to default colorspace (_i.e BGR in case of OpenCV_)**

----

_In this code, we want to display grayscale video when `w` key is pressed, and display default video colorspace when `e` key is pressed and quit when `q` key is pressed._

```python
# import libraries
from vidgear.gears import CamGear
import cv2

#Open video stream on first index(i.e. 0) device and change its colorspace to `HSV`.
stream = CamGear(source=0, colorspace = `COLOR_BGR2HSV`, time_delay=1, logging=True).start()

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
               stream.color_space = cv2.COLOR_HSV2BGR #For e.g HSV to back to BGR in this case
               stream.color_space = cv2.COLOR_BGR2GRAY #Now colorspace is GRAY
               one_time_flag = False #only execute one time

        #check for 'e' key-press and one_time_flag
        if key == ord("e") and not one_time_flag:
               stream.color_space = None  #NoneType colorspace means now colorspace is default colorspace (i.e BGR)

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

----

### Important Warning: :warning: 

#### Change `stream.color_space` variable extremely carefully!  

**Only change this variable to valid values which are supported by OpenCV and do it sequentially** (_i.e. like this: `BGR -> GRAY -> BGR -> HSV -> BGR` and **NOT** like this: ~`BGR -> HSV -> HLS -> GRAY`~, since you cannot change HSV to HLS directly_)

**Check all the valid OpenCV's colorspace conversions [here](https://docs.opencv.org/3.1.0/d7/d1b/group__imgproc__misc.html#ga4e0972be5de079fed4e3a10e24ef5ef0)**

----
