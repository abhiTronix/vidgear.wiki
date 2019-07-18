# VideoGear :gear: 
This a common class to access any of the `vidgear` primary VideoCapturing classes(i.e. [PiGear](https://github.com/abhiTronix/vidgear/wiki/PiGear-Class) and [CamGear](https://github.com/abhiTronix/vidgear/wiki/CamGear-Class)), separated by **`enablePiCamera`** flag. This Class accepts different attributes and parameters based on the class that is being accessed currently. 

Furthermore, this class now provides a complete wrapper around vidGear's [**Real-Time video Stabilizer**](https://github.com/abhiTronix/vidgear/wiki/Stabilizer-Class) class that henceforth enables awesome multi-threaded stabilization for any video stream with just a single line. <img src="https://raw.githubusercontent.com/abhiTronix/Imbakup/master/Images/new.gif" />

### Notes: :bulb:  

* **It is advised to turn logging parameter ON (i.e `logging =True`) on the first run, to easily identify runtime errors!**
* **Use `framerate` class variable to retrieve framerate of input video stream.**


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
**You can find complete example and other related information for VideoGear usage with Stabilization Mode in this dedicated [Wiki](https://github.com/abhiTronix/vidgear/wiki/Real-time-Video-Stabilization#2-using-videogear-class-with-stabilization-activated-recommended)** 

&nbsp; 

## Attributes and Parameters: :wrench: 

* **`enablePiCamera`**(_boolean_): set this flag to access [PiGear](https://github.com/abhiTronix/vidgear/wiki/PiGear-Class) or [CamGear](https://github.com/abhiTronix/vidgear/wiki/CamGear-Class) class respectively. _This means the if `enablePiCamera` flag is `True`, `PiGear` class will be accessed and if `False`, the `camGear` Class will be accessed._ Its default value is `False`.

* ***Plus any of parameters available with [PiGear Class](https://github.com/abhiTronix/vidgear/wiki/PiGear-Class#attributes-and-parameters) and [CamGear Class](https://github.com/abhiTronix/vidgear/wiki/CamGear-Class#attributes) based on which class is currently being accessed by the user.***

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

