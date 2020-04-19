<h1 align="center">
  <img src="https://abhitronix.github.io/img/vidgear/vidgear logo.svg" alt="VidGear Logo" width="50%"/>
</h1>

# VideoGear API
_VideoGear API provides a special internal wrapper around VidGear's exclusive [**Video Stabilizer**](Stabilizer-Class) class. Furthermore, VideoGear API can provide internal access to both [CamGear](CamGear) and [PiGear](PiGear) APIs separated by a special [**`enablePiCamera`**](#1-basic-usage) flag._ Thereby, this API holds the exclusive power for any incoming VideoStream from any source, whether it is real-time or not, to stabilize it directly with minimum latency and memory requirements.

### Tip: :bulb:  

* *It is advised to turn logging parameter ON (i.e `logging =True`) on the first run, to easily identify runtime errors!*

&nbsp; 

## Importing:

You can import VideoGear as follows:
```python
from vidgear.gears import VideoGear
```

&nbsp; 

## Usage: :hammer: 

### 1. Basic Usage:
VideoGear contains special [**`enablePiCamera`**](#attributes-and-parameters-wrench) flag that provide internal access to both [CamGear](CamGear) and [PiGear](PiGear) APIs and thereby only one of them can be accessed at a given instance. _**Also, the additional attributes and parameters of VideoGear are based on one of the API currently being accessed**_. Those parameters for PiGear API is discussed [here](PiGear#parameters-and-attributes-wrench) and CamGear API [here](CamGear#parameters-and-attributes-wrench) can be substituted directly as shown below:

_In this example code we are accessing the Raspberry Pi camera module stream through VideoGear API directly by using `enablePiCamera` flag._ 

```python
# import libraries
from vidgear.gears import VideoGear
import cv2

options = {"hflip": True, "exposure_mode": "auto", "iso": 800, "exposure_compensation": 15, "awb_mode": "horizon", "sensor_mode": 0} # define tweak parameters

stream = VideoGear(enablePiCamera = True, resolution=(320, 240), framerate=60, logging = True, **options).start() # define various attributes and start the stream

# infinite loop
while True:
	
	frame = stream.read()
	# read frames

	# check if frame is None
	if frame is None:
		#if True break the infinite loop
		break
	
	# do something with frame here
	
	cv2.imshow("Output Frame", frame)
	# Show output window

	key = cv2.waitKey(1) & 0xFF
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

### 2. Using Real-Time Video Stabilizer: <img src="https://raw.githubusercontent.com/abhiTronix/Imbakup/master/Images/new.gif" />

**Below is a snapshot of a VideoGear Stabilizer in action:**

<p align="center">
  <img src="https://github.com/abhiTronix/Imbakup/raw/master/Images/stabilizer.gif" alt="VideoGear Stabilizer in action!" />
  <br>
  <sub><i>Original Video Courtesy <a href="http://liushuaicheng.org/SIGGRAPH2013/database.html" title="opensourced video samples database">@SIGGRAPH2013</a></i></sub>
</p>



**Code to generate above VideoGear API Stabilized Video** : (_See more details and usage examples [here](https://github.com/abhiTronix/vidgear/wiki/Real-time-Video-Stabilization#real-time-video-stabilization)_)

```python
# import required libraries
from vidgear.gears import VideoGear
import numpy as np
import cv2

# open any valid video stream with stabilization enabled(`stabilize = True`)
stream_stab = VideoGear(source="test.mp4", stabilize=True).start()

# open same stream without stabilization for comparison
stream_org = VideoGear(source="test.mp4").start()

# loop over
while True:

    # read stabilized frames
    frame_stab = stream_stab.read()

    # check for stabilized frame if Nonetype
    if frame_stab is None:
        break

    # read un-stabilized frame
    frame_org = stream_org.read()

    # concatenate both frames
    output_frame = np.concatenate((frame_org, frame_stab), axis=1)

    # put text over concatenated frame
    cv2.putText(
        output_frame, "Before", (10, output_frame.shape[0] - 10), cv2.FONT_HERSHEY_SIMPLEX,
        0.6, (0, 255, 0), 2,
    )
    cv2.putText(
        output_frame, "After", (output_frame.shape[1] // 2 + 10, output_frame.shape[0] - 10),
        cv2.FONT_HERSHEY_SIMPLEX,
        0.6, (0, 255, 0), 2,
    )

    # Show output window
    cv2.imshow("Stabilized Frame", output_frame)

    # check for 'q' key if pressed
    key = cv2.waitKey(1) & 0xFF
    if key == ord("q"):
        break

# close output window
cv2.destroyAllWindows()

# safely close both video streams
stream_org.stop()
stream_stab.stop()
```

&nbsp; 

## Attributes and Parameters: :wrench: 

* **`enablePiCamera`**(_boolean_): set this flag to access [PiGear](PiGear) or [CamGear](CamGear) API respectively. _This means the if `enablePiCamera` flag is `True`, `PiGear` API will be accessed and if `False`, the `CamGear` API will be accessed._ Its default value is `False`. See usage example [above](#1-basic-usage)

* ***Plus any of the parameters available with [PiGear API](PiGear#attributes-and-parameters) and [CamGear API](CamGear#attributes) based on which API is currently being accessed by the user. See usage example [above](#1-basic-usage)*** 

* **stabilize:**(_boolean_) set this flag to enable access to VidGear's Stabilizer Class. This flag can be easily set to `True`(_to enable_) or unset to `False`(_to disable_) this mode. Its default value is `False`.

* ** **options:**(_dict_) can be used in addition, to pass **user-defined parameter parameter** supported by VidGear's Stabilizer class. These parameters can be used to alter the properties of Stabilizer Class On-the-Fly.

  * **Supported valid dict keys are:** 

    * **`SMOOTHING_RADIUS`** (_int_) : to alter averaging window size. It handles the quality of stabilization at the expense of latency and sudden panning. Larger its value, less will be panning, more will be latency and vice-versa.
    * **`BORDER_SIZE`** (_int_) :  to change extended border size that compensates for stabilized output video frames motions. Its default value is `0`(no borders).

    * **`CROP_N_ZOOM`**(_bool_): enables the feature where it crops and zooms frames(to original size) to reduce the black borders from stabilization being too noticeable _(similar to the feature available in Adobe AfterEffects)_
. It works in conjunction with the `BORDER_SIZE` attribute, i.e. when this attribute is enabled  `BORDER_SIZE` will be used for cropping border instead of making them.
	
    * **`BORDER_TYPE`** (_string_) : to change the extended border style. Valid border types are `'black', 'reflect', 'reflect_101', 'replicate' and 'wrap'`. You can learn more about it [here](https://docs.opencv.org/3.1.0/d2/de8/group__core__array.html#ga209f2f4869e304c82d07739337eae7c5).

      ***:warning: Altering `BORDER_TYPE` parameter is disabled while `CROP_N_ZOOM` is enabled!***
  
    * **Usage:** You can easily pass these parameters to `**options` dict as follows:

    ```python
    options = {'SMOOTHING_RADIUS': 25, 'BORDER_SIZE': 10, 'CROP_N_ZOOM' : True,  'BORDER_TYPE': 'black'}
    ```

* **logging:**(_boolean_) set this flag to enable/disable error logging essential for debugging. Its default value is `False`.

