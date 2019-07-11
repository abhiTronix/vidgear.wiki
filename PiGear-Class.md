# PiGear :gear: 

This class is similar to CamGear but made exclusively targets any Raspberry Pi Camera Modules such as [OmniVision OV5647 Camera Module](https://github.com/techyian/MMALSharp/wiki/OmniVision-OV5647-Camera-Module) and [Sony IMX219 Camera Module](https://github.com/techyian/MMALSharp/wiki/Sony-IMX219-Camera-Module). To interface with these modules correctly, this class provide a complete multithreaded wrapper around [Picamera](https://github.com/waveform80/picamera) libraries along with [OpenCV](https://github.com/opencv/opencv) and [numpy](https://www.numpy.org/) to process incoming data into valid frames locally. Hence enjoy everything related to video processing in Raspberry Pi under singlehood with PiGear.

### Important: :warning:  
* ***Make sure to [enable Raspberry Pi hardware specific settings](https://picamera.readthedocs.io/en/release-1.13/quickstart.html) prior using this library.***

&nbsp;
 
## Importing:
You can import this class as follows:
```python
from vidgear.gears import PiGear
```
&nbsp; 

## Usage: :hammer: 
PiGear Class supports various tweak [parameters and attributes](https://github.com/abhiTronix/vidgear/wiki/PiGear-Class#attributes-and-parameters) available within Picamera's [picamera](https://picamera.readthedocs.io/en/release-1.13/api_camera.html#picamera) class. These can be applied to stream when it's being initiated. The complete example is as follows:
```python
# import libraries
from vidgear.gears import PiGear
import cv2

options = {"hflip": True, "exposure_mode": "auto", "iso": 800, "exposure_compensation": 15, "awb_mode": "horizon", "sensor_mode": 0} # define tweak parameters

stream = PiGear(resolution=(320, 240), framerate=60, time_delay=2,  logging = True, **options).start() # define various attributes and start the stream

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
1. **`resolution`**(*tuple*): sets the resolution `(width,height)`. Its default value is `(640,480)`. More information [here](https://picamera.readthedocs.io/en/release-1.13/api_camera.html#picamera.PiCamera.resolution).

2. **`framerate`**(integer): sets the framerate.  Its default value is `25`. More information [here](https://picamera.readthedocs.io/en/release-1.13/api_camera.html#picamera.PiCamera.framerate).

3. **`colorspace`**(string): set the colorspace of the video stream. Its default value is `None`. **Check out its detailed Usage [here](https://github.com/abhiTronix/vidgear/wiki/Colorspace-Manipulation#colorspace-manipulation)**

4. **`logging`**(boolean): set this flag to `enable/disable` error logging essential for debugging. Its default value is `False`.

5. **`time_delay`**(int): set the time delay(in seconds) before start reading the frames. This delay is essentially required for Raspi camera to warm-up. Its default value is `0`.

6. **`**options`**(dict): can be used to tweak any parameter supported by [PiCamera](https://picamera.readthedocs.io/en/release-1.13/api_camera.html) class to the input raspicam video stream. These attribute provides the flexibility to manipulate raspicam video stream various properties `like brightness, saturation, senor_mode, resolution etc.` easily. **These parameters can be passed using this `**option` dict as follows:**
   ```python
   options = {"hflip": True, "exposure_mode": "auto", "iso": 800, "exposure_compensation": 15, "awb_mode": "horizon", "sensor_mode": 0} 
   ```
   **:bulb:All supported parameters are listed in [PiCamera Docs.](https://picamera.readthedocs.io/en/release-1.13/api_camera.html)**
