<h1 align="center">
  <img src="https://abhitronix.github.io/img/vidgear/vidgear logo.svg" alt="VidGear Logo" width="50%"/>
</h1>

# Colorspace Manipulation for VideoCapture Gears

All VideoCapture Gears namely CamGear, PiGear, ScreenGear, and VideoGear *supports On-the-fly Video Source ColorSpace conversion/manipulation.* 

### There are two ways to alter Colorspace Manipulation Feature:

#### A. By using the colorspace parameter:
  Primarily, this feature can be activated/controlled easily by the **`colorspace` parameter** of the respective Gear API for setting default input video stream colorspace during their initialization. 

#### B. By using Direct Colorspace conversions parameter:
  Alternatively, at any instance, the **`color_space` integer global variable** can be used for direct colorspace conversion at runtime.

  **:warning: `color_space` global variable is disabled in VideoGear!**

▶️ **_Usage example is given [below](#basic-usage-hammer)._**

&nbsp; 

## Supported colorspace conversions:

Any conversion from default video source colorspace (i.e. BGR in case of OpenCV) to any other colorspace and vice-versa(*use `None` to revert*) is possible and thereby supported. See [below table](https://github.com/abhiTronix/vidgear/wiki/Colorspace-Manipulation#list-of-supported-conversion-values-for-a-video-sourcewith-default-bgr-colorspace) for **conversion-values for a default BGR-colorspace videosource**. 

&nbsp; 

### Important Note :warning:  

  * **The `color_space` global variable is disabled in VideoGear, calling it will result in Value Error!**
 
  * **Kindly disable [**Threaded Queue Mode**](https://github.com/abhiTronix/vidgear/wiki/Threaded-Queue-Mode#2-manually-disablingenabling-of-threaded-queue-mode) while using global `color_space` variable for [**direct colorspace conversions**](#b-by-using-direct-colorspace-conversion) only, otherwise it may result in delayed/incorrect results.**

  * **Incorrect `colorspace` value will change to `color_space = None` (i.e revert to default BGR**)

&nbsp; 

## List of Supported Conversion-Values for a Video source(with default BGR-colorspace):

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

**:bulb: You can check other OpenCV Colorspace Conversion Codes [here](https://docs.opencv.org/master/d8/d01/group__imgproc__color__conversions.html#ga4e0972be5de079fed4e3a10e24ef5ef0).**

&nbsp; 

## Basic Usage: :hammer: 

A basic example of `colorspace` parameter for setting default input video stream colorspace and the global **`color_space`** variable for [direct colorspace conversion](b-by-using-direct-colorspace-conversion) in CamGear (_similiar usage in other Gears too_) is as follows:

_In this code we will start an HSV video and then we want to display grayscale video when `w` key is pressed, and display LAB (a.k.a CieLAB) colorspace when `e` key is pressed, finally default colorspace when `s` key is pressed and quit when `q` key is pressed._

```python
# import libraries
from vidgear.gears import CamGear
import cv2

#Open video stream on first index(i.e. 0) device and change its colorspace to `HSV`.
stream = CamGear(source=0, colorspace = 'COLOR_BGR2HSV', time_delay=1, logging=True).start()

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

	#check for 'w' key-press
	if key == ord("w"):
		   #directly change colorspace at any instant
		   stream.color_space = cv2.COLOR_BGR2GRAY #Now colorspace is GRAY
		  
	#check for 'e' key-press
	if key == ord("e"):
		   stream.color_space = cv2.COLOR_BGR2LAB  #Now colorspace is CieLAB
   
	#check for 's' key-press
	if key == ord("s"):
		   stream.color_space = None #Now colorspace is default(ie BGR)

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
