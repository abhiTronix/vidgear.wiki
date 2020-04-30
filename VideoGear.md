<h1 align="center">
  <img src="https://abhitronix.github.io/img/vidgear/vidgear logo.svg" alt="VidGear Logo" width="50%"/>
</h1>

# VideoGear API

> VideoGear API provides a special internal wrapper around VidGear's exclusive [**Video Stabilizer**](Stabilizer-Class) class.

Furthermore, VideoGear API can provide internal access to both [CamGear](CamGear) and [PiGear](PiGear) APIs separated by a special [**`enablePiCamera`**](#1-basic-usage) flag. Thereby, this API holds the exclusive power for any incoming VideoStream from any source, whether it is real-time or not, to stabilize it directly with minimum latency and memory requirements.

&nbsp;

---
### Tip: :bulb:  

* *It is advised to turn logging parameter ON (i.e `logging = True`) on the first run, to easily identify runtime errors!*
---

&nbsp; 

&nbsp;

### Table of Contents:

* [**Importing**](#importing)
* [**Usage**](#usage-hammer)
  * [VidGear: Basic Usage](#1-basic-usage)
  * [VidGear: Using Real-Time Video Stabilizer](#2-using-real-time-video-stabilizer)
* [**Parameters and Attributes**](#parameters-and-attributes-wrench)

&nbsp; 

&nbsp;

## Importing:

You can import VideoGear as follows:

```python
from vidgear.gears import VideoGear
```

&nbsp; 

&nbsp; 

## Usage: :hammer: 

### 1. Basic Usage:

> VideoGear contains special [**`enablePiCamera`**](#attributes-and-parameters-wrench) flag that provide internal access to both [CamGear](CamGear) and [PiGear](PiGear) APIs and thereby only one of them can be accessed at a given instance.

The additional parameters of VideoGear are based on one of the API _([PiGear API](PiGear#parameters-and-attributes-wrench) and [CamGear API](CamGear#parameters-and-attributes-wrench))_ whichever currently being accessed, thereby can be substituted directly as follows:


```python
# import required libraries
from vidgear.gears import VideoGear
import cv2

# add various Picamera tweak parameters to dictionary
options = {"hflip": True, "exposure_mode": "auto", "iso": 800, "exposure_compensation": 15, "awb_mode": "horizon", "sensor_mode": 0}

# open pi video stream with defined parameters
stream = VideoGear(enablePiCamera=True, resolution=(640, 480), framerate=60, logging = True, **options).start() 

# loop over
while True:

    # read frames from stream
    frame = stream.read()

    # check for frame if Nonetype
    if frame is None:
        break


    # {do something with the frame here}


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
```
&nbsp; 

### 2. Using Real-Time Video Stabilizer:

> VideoGear API provides a special internal wrapper around VidGear's exclusive [**Video Stabilizer**](Stabilizer-Class) class.

**Below is a snapshot of a VideoGear Stabilizer in action:** (_See more details [here](https://github.com/abhiTronix/vidgear/wiki/Real-time-Video-Stabilization#real-time-video-stabilization)_)

<p align="center">
  <img src="https://github.com/abhiTronix/Imbakup/raw/master/Images/stabilizer.gif" alt="VideoGear Stabilizer in action!" />
  <br>
  <sub><i>Original Video Courtesy <a href="http://liushuaicheng.org/SIGGRAPH2013/database.html" title="opensourced video samples database">@SIGGRAPH2013</a></i></sub>
</p>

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

&nbsp; 

## Attributes and Parameters: :wrench: 

* **`enablePiCamera`** (_boolean_) : set this flag to access [PiGear](PiGear) or [CamGear](CamGear) API respectively. _This means the if `enablePiCamera` flag is `True`, `PiGear` API will be accessed and if `False`, the `CamGear` API will be accessed._ Its default value is `False`. See usage example [above](#1-basic-usage).

* ***Plus any of the parameters available with [PiGear API](PiGear#attributes-and-parameters) and [CamGear API](CamGear#attributes) based on which API is currently being accessed by the user. See usage example [above](#1-basic-usage).*** 

* **`stabilize`** (_boolean_) : set this flag to enable access to [Stabilizer Class](Stabilizer-Class#stabilizer-class-api). This flag can be easily set to `True`(_to enable_) or unset to `False`(_to disable_) this mode. Its default value is `False`.

* **`**options`** (_dict_) : can be used in addition, to pass *User-defined parameters* supported by [Stabilizer Class](Stabilizer-Class#stabilizer-class-api). These parameters can be used to alter the properties of Stabilizer Class easily as follows:

  **Supported valid dict keys are:** 

    * **`SMOOTHING_RADIUS`** (_integer_) : to alter averaging window size. It basically handles the quality of stabilization at the expense of latency and sudden panning. Larger its value, less will be panning, more will be latency and vice-versa. Its default value is `25`. You can easily pass this parameter as follows:

      ```python
      options = {'SMOOTHING_RADIUS': 30}
      ```

    * **`BORDER_SIZE`** (_integer_) : enables the feature to extend border size that compensates for stabilized output video frames motions. Its default value is `0`(no borders). You can easily pass this parameter as follows:

      ```python
      options = {'BORDER_SIZE': 10}
      ```

    * **`CROP_N_ZOOM`**(_boolean_): enables the feature where it crops and zooms frames(to original size) to reduce the black borders from stabilization being too noticeable _(similar to the Stabilized, cropped and Auto-Scaled feature available in Adobe AfterEffects)_. It simply works in conjunction with the `BORDER_SIZE` attribute, i.e. when this attribute is enabled,  `BORDER_SIZE` will be used for cropping border instead of extending them. Its default value is `False`. You can easily pass this parameter as follows:

      ```python
      options = {'BORDER_SIZE': 10, 'CROP_N_ZOOM' : True}
      ```
	
    * **`BORDER_TYPE`** (_string_) : to change the extended border style. Valid border types are `'black'`, `'reflect'`, `'reflect_101'`, `'replicate'` and `'wrap'`, learn more about it [here](https://docs.opencv.org/3.1.0/d2/de8/group__core__array.html#ga209f2f4869e304c82d07739337eae7c5). Its default value is `'black'`. You can easily pass this parameter as follows:

      ```python
      options = {'BORDER_TYPE': 'black'}
      ```

      :warning: *Altering `BORDER_TYPE` parameter is disabled while `CROP_N_ZOOM` is enabled!*

* **`logging`** (_boolean_) : set this flag to enable/disable error logging essential for debugging. Its default value is `False`.

&nbsp; 
