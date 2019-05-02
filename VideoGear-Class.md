# VideoGear :gear: 
This a common class to access any of the `vidgear` primary VideoCapturing classes(i.e. [PiGear](https://github.com/abhiTronix/vidgear/wiki/PiGear-Class) and [CamGear](https://github.com/abhiTronix/vidgear/wiki/CamGear-Class)), separated by `enablePiCamera` flag. This Class accepts different attributes and parameters based on the class that is being accessed currently.

---

#### Notes: :bulb:  

* **It is advised to turn logging parameter ON (i.e `logging =True`) on the first run, to easily identify runtime errors!**
* **Use `framerate` class variable to retrieve framerate of input video stream.**
---

&nbsp; 

## Importing:

You can import this class as follows:
```python
from vidgear.gears import VideoGear
```

&nbsp; 

## Usage: :hammer: 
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

## Attributes and Parameters: :wrench: 

* **`enablePiCamera`**(boolean): set this flag to access [PiGear](https://github.com/abhiTronix/vidgear/wiki/PiGear-Class) or [CamGear](https://github.com/abhiTronix/vidgear/wiki/CamGear-Class) class respectively. _This means the if `enablePiCamera` flag is `True`, `PiGear` class will be accessed and if `False`, the `camGear` Class will be accessed._ Its default value is `False`.

* ***Plus any of parameters available with [PiGear Class](https://github.com/abhiTronix/vidgear/wiki/PiGear-Class#attributes-and-parameters) and [CamGear Class](https://github.com/abhiTronix/vidgear/wiki/CamGear-Class#attributes) based on which class is currently being accessed by the user.***
