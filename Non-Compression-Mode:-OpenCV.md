<h1 align="center">
  <img src="https://abhitronix.github.io/img/vidgear/vidgear logo.svg" alt="VidGear Logo" width="50%"/>
</h1>

# Non-Compression Mode: Built upon OpenCV VideoWriter Class

> _In WriteGear, When `compression_mode` parameter is disabled(.i.e [**`compression_mode = False`**](https://github.com/abhiTronix/vidgear/wiki/WriteGear#parameters-and-attributes-wrench)), WriteGear utilizes basic OpenCV's inbuilt [**VideoWriter API**](https://docs.opencv.org/master/dd/d9e/classcv_1_1VideoWriter.html#ad59c61d8881ba2b2da22cff5487465b5) for encoding multimedia files._

This class supports tweaking all available parameters/properties supported by OpenCV's [**VideoWriter API**](https://docs.opencv.org/master/dd/d9e/classcv_1_1VideoWriter.html#ad59c61d8881ba2b2da22cff5487465b5), but this mode lacks the ability to control output quality and other important features like _lossless video compression, audio encoding, etc._, which are available with WriteGear's [Compression Mode](https://github.com/abhiTronix/vidgear/wiki/Compression-Mode:-FFmpeg) only.

&nbsp; 

&nbsp;

### Table of Contents:

* [**Important Information**](#important-information-warning)
* [**Output Parameters**](#output-parameters)
  * [Supported FOURCC Codecs](#supported-fourcc-codecs)
  * [Supported Parameters](#supported-parameters)
* [**Basic Usage**](#basic-usage)
  * [Bare-Minimum Example (Non-Compression Mode)](#bare-minimum-example-non-compression-mode)
* [**Advanced Usage (Non-Compression Mode)**](#advanced-usage-non-compression-mode)
  * [WriteGear API(Non-Compression Mode) with Variable Output Parameters](#1-writegear-apinon-compression-mode-with-variable-output-parameters)
  * [WriteGear API (Non-Compression Mode) with OpenCV directly](#2-writegear-api-non-compression-mode-with-opencv-directly)



&nbsp; 

&nbsp; 

----

### Important Information: :warning: 

* ***DO NOT** feed frames to WriteGear with different dimensions or channels!, otherwise WriteGear will exit with `ValueError`.*

* *In case WriteGear API fails to detect valid FFmpeg executables on your system, it will automatically switches to this(Non-Compression) Mode.*

----

&nbsp; 

&nbsp;


## Output Parameters:

> WriteGear provides us flexible control over OpenCV's VideoWriter API in Non-Compression Mode.

To provide this functionality, WriteGear API provides `**output_param` dictionary parameter, which accepts all parameters supported by [OpenCV's VideoWriter API](https://docs.opencv.org/master/dd/d9e/classcv_1_1VideoWriter.html#ad59c61d8881ba2b2da22cff5487465b5) which can be passed as follows:

*For example, To use [`MJPG`](http://www.fourcc.org/mjpg/) as FOURCC codec in Non-Compression Mode, we can pass required parameters as follows:*

```python
output_params = {"-fourcc":"MJPG", "-fps": 30} 
```
and thereby, you can pass this dictionary to WriteGear API as shown in [this example](https://github.com/abhiTronix/vidgear/wiki/Non-Compression-Mode:-OpenCV#1-writegear-apinon-compression-mode-with-vidgear-gears).

&nbsp;

### Supported FOURCC Codecs:

**FOURCC** is a 4-character code of the codec used to encode video frames in Non-Compression Mode. But remember we can't manipulate its compression properties as possible with [Compression Mode encoders](https://github.com/abhiTronix/vidgear/wiki/Compression-Mode:-FFmpeg).

Tip:bulb:: _List of all supported FOURCC codecs can found [here ➶](http://www.fourcc.org/codecs.php)_

&nbsp;

### Supported Parameters:

Non-Compression Mode only gives access to a limited number of parameters, which are as follows:

| *Parameters* | *Description* |
|:-----------:|-------------|
|`-fourcc`| _4-character code of codec used to encode frames_ |
|`-fps`| _controls the framerate of output video(Default value: 25)_ |
|`-backend`| (optional) _In case of multiple backends, this parameter allows us to specify VideoWriter API's backends to use. Its valid values are `CAP_FFMPEG` or `CAP_GSTREAMER`(if enabled)_  |
|`-color`| (optional) _If it is not zero(0), the encoder will expect and encode color frames, otherwise it will work with grayscale frames (the flag is currently supported on Windows only)_ |

***:warning: Note: `-height` and `-width` parameter are no longer supported and are automatically derived from the input data.*** 

&nbsp; 

&nbsp;

## Basic Usage

### Bare-Minimum Example (Non-Compression Mode):

```python
# import required libraries
from vidgear.gears import CamGear
from vidgear.gears import WriteGear
import cv2

# open any valid video stream(for e.g `myvideo.avi` file)
stream = CamGear(source='myvideo.avi').start() 

# Define writer with Non-compression mode and suitable output filename for e.g. `Output.mp4`
writer = WriteGear(output_filename = 'Output.mp4', compression_mode=False) 

# loop over
while True:

    # read frames from stream
    frame = stream.read()

    # check for frame if Nonetype
    if frame is None:
        break


    # {do something with the frame here}


    # write frame to writer
    writer.write(frame)

    # Show output window
    cv2.imshow("Output Frame", frame)

    # check for 'q' key if pressed
    key = cv2.waitKey(1) & 0xFF
    if key == ord("q"):
        break

# close output window
cv2.destroyAllWindows()

# safely close video stream
stream.stop()

# safely close writer
writer.close()
```

&nbsp; 

&nbsp; 

## Advanced Usage (Non-Compression Mode): 

&nbsp; 

---
### Important Note: :warning: 

* *Always use `writer.close()` at the very end of the main code. **NEVER USE IT INBETWEEN CODE** to avoid undesired behavior.*
---

&nbsp; 


### 1. WriteGear API(Non-Compression Mode) with Variable Output Parameters:

> Non-Compression mode provides flexible control over OpenCV's VideoWriter API and also can be used in conjunction with any of Video Capture Gears. 

The complete example with `compression_mode = False` is as follows:

```python
# import required libraries
from vidgear.gears import VideoGear
from vidgear.gears import WriteGear
import cv2


# define suitable tweak parameters for your stream.
options = {"CAP_PROP_FRAME_WIDTH ":320, "CAP_PROP_FRAME_HEIGHT":240, "CAP_PROP_FPS ":60}

# define suitable tweak parameters for writer
output_params = {"-fourcc":"MJPG", "-fps": 30}

# open live video stream on webcam at first index(i.e. 0) device and apply source tweak parameters
stream = VideoGear(source=0, logging=True, **options).start()

# Define writer with defined parameters and suitable output filename for e.g. `Output.mp4`
writer = WriteGear(output_filename = 'Output.mp4', compression_mode=False, logging = True, **output_params)


# loop over
while True:

    # read frames from stream
    frame = stream.read()

    # check for frame if Nonetype
    if frame is None:
        break


    # {do something with the frame here}
    # lets convert frame to gray for this example
    gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)

    # write gray frame to writer
    writer.write(gray)

    # Show output window
    cv2.imshow("Output Gray Frame", gray)

    # check for 'q' key if pressed
    key = cv2.waitKey(1) & 0xFF
    if key == ord("q"):
        break

# close output window
cv2.destroyAllWindows()

# safely close video stream
stream.stop()

# safely close writer
writer.close()
```
&nbsp; 

### 2. WriteGear API (Non-Compression Mode) with OpenCV directly: 

> You can easily use WriterGear directly with any Video Processing library(_For e.g OpenCV itself_).  

The complete example with `compression_mode = False` is as follows:

```python
# import required libraries
from vidgear.gears import WriteGear
import cv2

# define suitable tweak parameters for writer
output_params = {"-fourcc":"MJPG", "-fps": 30}

# Open suitable video stream, such as webcam on first index(i.e. 0)
stream = cv2.VideoCapture(0) 

# Define writer with defined parameters and suitable output filename for e.g. `Output.mp4`
writer = WriteGear(output_filename = 'Output.mp4', compression_mode=False, logging = True, **output_params)

# loop over
while True:

    # read frames from stream
    (grabbed, frame) = stream.read()

    # check for frame if not grabbed
    if not grabbed:
      break

    # {do something with the frame here}
    # lets convert frame to gray for this example
    gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)

    # write gray frame to writer
    writer.write(gray)

    # Show output window
    cv2.imshow("Output Gray Frame", gray)

    # check for 'q' key if pressed
    key = cv2.waitKey(1) & 0xFF
    if key == ord("q"):
        break

# close output window
cv2.destroyAllWindows()

# safely close video stream
stream.stop()

# safely close writer
writer.close()
```

&nbsp; 
