<h1 align="center">
  <img src="https://abhitronix.github.io/img/vidgear/vidgear logo.svg" alt="VidGear Logo" width="50%"/>
</h1>

## VideoGear API
VideoGear API provides a special internal wrapper around VidGear's exclusive [**Video Stabilizer**](https://github.com/abhiTronix/vidgear/wiki/Stabilizer-Class) class. Furthermore, VideoGear API can provide internal access to both [CamGear](https://github.com/abhiTronix/vidgear/wiki/CamGear)) and [PiGear](https://github.com/abhiTronix/vidgear/wiki/PiGear) APIs separated by a special flag. Thereby, _this API holds the exclusive power for any incoming VideoStream from any source, whether it is live or not, to stabilize it directly with minimum latency and memory requirements._

### Notes: :bulb:  

* **It is advised to turn logging parameter ON (i.e `logging =True`) on the first run, to easily identify runtime errors!**

&nbsp; 

## Importing:

You can import this class as follows:
```python
from vidgear.gears import VideoGear
```

&nbsp; 

## Usage: :hammer: 

### 1. Basic Usage:
VideoGear Class contains [`enablePiCamera`](https://github.com/abhiTronix/vidgear/wiki/VideoGear-Class#attributes-and-parameters) flag that separates access to both VideoCapturing classes and therefore only one of them can be accessed at a time. _**The additional Attributes and parameters of this class are based on the class being accessed currently**_. Those parameters for PiGear Class is discussed [here](https://github.com/abhiTronix/vidgear/wiki/PiGear-Class#attributes-and-parameters) and CamGear Class [here](https://github.com/abhiTronix/vidgear/wiki/CamGear-Class#attributes). The complete example(with `enablePiCamera` flag enabled) is as follows:
```python
# import libraries
from vidgear.gears import VideoGear
import cv2

options = {"hflip": True, "exposure_mode": "auto", "iso": 800, "exposure_compensation": 15, "awb_mode": "horizon", "sensor_mode": 0} # define tweak parameters

stream = VideoGear(enablePiCamera = True, resolution=(320, 240), framerate=60, time_delay=2, logging = True, **options).start() # define various attributes and start the stream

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
  <sub><i>Original Video Courtesy<a href="http://liushuaicheng.org/SIGGRAPH2013/database.html" title="opensourced video samples database">@SIGGRAPH2013</a></i></sub>
</p>


Code to generate above VideoGear API Stabilized Video **(_See more detailed usage examples [here](Real-time-Video-Stabilization#usage)_)** : 

```python
# import libraries
from vidgear.gears import VideoGear
import numpy as np
import cv2

stream_stab = VideoGear(source='test.mp4', stabilize = True).start() # To open any valid video stream with `stabilize` flag set to True.
stream_org = VideoGear(source='test.mp4').start() # open same stream without stabilization for comparison

# infinite loop
while True:
  
  frame_stab = stream_stab.read()
  # read stabilized frames

  # check if frame is None
  if frame_stab is None:
    #if True break the infinite loop
    break
  
  #read original frame
  frame_org = stream_org.read()

  #concatenate both frames
  output_frame = np.concatenate((frame_org, frame_stab), axis=1)

  #put text
  cv2.putText(output_frame, "Before", (10, output_frame.shape[0] - 10),cv2.FONT_HERSHEY_SIMPLEX, 0.6, (0,255,0), 2)
  cv2.putText(output_frame, "After", (output_frame.shape[1]//2+10, frame.shape[0] - 10),cv2.FONT_HERSHEY_SIMPLEX, 0.6, (0,255,0), 2)
  
  cv2.imshow("Stabilized Frame", output_frame)
  # Show output window

  key = cv2.waitKey(1) & 0xFF
  # check for 'q' key-press
  if key == ord("q"):
    #if 'q' key-pressed break out
    break

cv2.destroyAllWindows()
# close output window
stream_org.stop()
stream_stab.stop()
# safely close video streams.
```

&nbsp; 

## Attributes and Parameters: :wrench: 

* **`enablePiCamera`**(_boolean_): set this flag to access [PiGear](https://github.com/abhiTronix/vidgear/wiki/PiGear-Class) or [CamGear](https://github.com/abhiTronix/vidgear/wiki/CamGear-Class) API respectively. _This means the if `enablePiCamera` flag is `True`, `PiGear` API will be accessed and if `False`, the `CamGear` API will be accessed._ Its default value is `False`.

* ***Plus any of parameters available with [PiGear API](https://github.com/abhiTronix/vidgear/wiki/PiGear-Class#attributes-and-parameters) and [CamGear API](https://github.com/abhiTronix/vidgear/wiki/CamGear-Class#attributes) based on which class is currently being accessed by the user.***

* ### Video Stabilizer specific flags:

  * **stabilize:**(_boolean_) set this flag to enable access to VidGear's Stabilizer Class. This flag can be easily set to `True`(_to enable_) or unset to `False`(_to disable_) this mode. Its default value is `False`.

  * ** **options:**(_dict_) can be used in addition, to pass **user-defined parameter parameter** supported by VidGear's Stabilizer class. These parameters can be used to alter the properties of Stabilizer Class On-the-Fly.

    * **Supported valid dict keys are:** 
      * **`SMOOTHING_RADIUS`** (_int_) : to alter averaging window size. It handles the quality of stabilization at expense of latency and sudden panning. Larger its value, less will be panning, more will be latency and vice-versa.
      * **`BORDER_SIZE`** (_int_) : to alter output border cropping. It's will crops the border to reduce the black borders from stabilization being too noticeable. Larger its value, more will be cropping.			
      * **`BORDER_TYPE`** (_string_) : to change the border types. Valid border types are `'black', 'reflect', 'reflect_101', 'replicate' and 'wrap'`. You can learn more about it [here](https://docs.opencv.org/3.1.0/d2/de8/group__core__array.html#ga209f2f4869e304c82d07739337eae7c5).
  
    * **Usage:** You can easily pass these parameter to `**options` dict as follows:

      ``` options = {'SMOOTHING_RADIUS': 25, 'BORDER_SIZE': 0, 'BORDER_TYPE': 'black'}```


  * **logging:**(_boolean_) set this flag to enable/disable error logging essential for debugging. Its default value is `False`.

