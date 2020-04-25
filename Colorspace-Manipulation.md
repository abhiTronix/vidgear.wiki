<h1 align="center">
  <img src="https://abhitronix.github.io/img/vidgear/vidgear logo.svg" alt="VidGear Logo" width="50%"/>
</h1>

# Colorspace Manipulation for VideoCapture Gears

All VideoCapture Gears namely CamGear, PiGear, ScreenGear, and VideoGear supports internal on-the-fly Source ColorSpace conversion/manipulation. 

&nbsp; 

&nbsp; 

### Table of Contents

* [**Altering Colorspace**](#altering-colorspace)
* [**Supported colorspace conversions**](#supported-colorspace-conversions)
  * [Supported Conversion-Values for a OpenCV source _(with default BGR-colorspace)_](#supported-conversion-values-for-a-opencv-source-with-default-bgr-colorspace)
* [**Basic Usage**](#basic-usage-hammer)

&nbsp; 

&nbsp; 

## Altering Colorspace

### There are two ways to alter Source Colorspace:

* #### By using the `colorspace` parameter: _(Recommended)_
  
  Primarily, the **`colorspace`** _(string)_ parameter of the respective videocapture API can be used to easily altering the Colorspace of the input Source during that API's initialization.

* #### By using **`color_space`** global variable: 

  Alternatively, at any instance, the **`color_space`** _(integer)_ global variable can be used for direct Source colorspace conversion at runtime.

  :warning: *Using `color_space` global variable is disabled in VideoGear!*


&nbsp; 

&nbsp; 

---
### :warning: Important Information:

  * *The `color_space` global variable is **Disabled** in [VideoGear](https://github.com/abhiTronix/vidgear/wiki/VideoGear) API, calling it will result in `AttribueError`!*

  * *Incorrect `colorspace` parameter or `color_space` global variable value, will immediately revert Source colorspace to default `BGR`.*
---

&nbsp;

&nbsp;

## Supported colorspace conversions:

Any conversion from default video source colorspace _(i.e. **BGR** in case of OpenCV)_ to any other colorspace and vice-versa(*use `None` to revert back*), is possible and thereby supported. 

The following table exhibits conversion-values for a default `BGR` colorspace source: 

### Supported Conversion-Values for a OpenCV source _(with default BGR-colorspace)_:

:bulb: _You can directly substitute these conversion values in **`colorspace`**(string) parameter of the respective videocapture API._

| Supported Conversions Values | Description |
|:----:|:----| 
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

:bulb: *You can check the rest of OpenCV Colorspace Codes [here](https://docs.opencv.org/master/d8/d01/group__imgproc__color__conversions.html#ga4e0972be5de079fed4e3a10e24ef5ef0).*

&nbsp; 

&nbsp;

## Basic Usage: :hammer: 

> _In Vidgear, we easily manipulate Source Colorspace with `colorspace` parameter and the global **`color_space`** variable for runtime Source Colorspace conversions_

In this code we will start [**HSV**](https://en.wikipedia.org/wiki/HSL_and_HSV) (_a.k.a HSV(hue, saturation, value)_) as Source Colorspace in CamGear API (_similiar usage in other Gears too_), and then will display [**GRAY**](https://en.wikipedia.org/wiki/Grayscale) _(a.k.a Grayscale)_ colorspace when `w` key is pressed, and then display [**LAB**](https://en.wikipedia.org/wiki/CIELAB_color_space) _(a.k.a CIELAB)_ colorspace when `e` key is pressed, finally default colorspace _(i.e. **BGR**)_ when `s` key is pressed. Also, quit when `q` key is pressed.

```python
# import required libraries
from vidgear.gears import CamGear
import cv2

# Open any source of your choice, like Webcam first index(i.e. 0) and change its colorspace to `HSV`
stream = CamGear(source=0, colorspace = 'COLOR_BGR2HSV', logging=True).start()

# loop over
while True:
  
    # read HSV frames
    frame = stream.read()

    # check for frame if Nonetype
    if frame is None:
        break


    # {do something with the HSV frame here}


    # Show output window
    cv2.imshow("Output Frame", frame)

    # check for key if pressed
    key = cv2.waitKey(1) & 0xFF

    # check if 'w' key is pressed
    if key == ord("w"):
        #directly change colorspace at any instant
        stream.color_space = cv2.COLOR_BGR2GRAY #Now colorspace is GRAY
      
    # check for 'e' key is pressed
    if key == ord("e"):
        stream.color_space = cv2.COLOR_BGR2LAB  #Now colorspace is CieLAB
   
    # check for 's' key is pressed
    if key == ord("s"):
         stream.color_space = None #Now colorspace is default(ie BGR)

    # check for 'q' key is pressed
    if key == ord("q"):
      break

# close output window
cv2.destroyAllWindows()

# safely close video stream
stream.stop()
```

&nbsp;
