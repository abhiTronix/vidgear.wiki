<h1 align="center">
  <img src="https://abhitronix.github.io/img/vidgear/vidgear logo.svg" alt="VidGear Logo" width="50%"/>
</h1>

# PiGear API

_PiGear is similar to CamGear but exclusively made to support various Raspberry Pi Camera Modules (such as [OmniVision OV5647 Camera Module](https://github.com/techyian/MMALSharp/wiki/OmniVision-OV5647-Camera-Module) and [Sony IMX219 Camera Module](https://github.com/techyian/MMALSharp/wiki/Sony-IMX219-Camera-Module))._ To interface with these modules correctly, PiGear provides a flexible multi-threaded wrapper around complete [****_picamera_****](https://github.com/waveform80/picamera) python library and provides us the ability to exploit its various important parameters like [`brightness, saturation, sensor_mode, iso, exposure, etc.`](https://picamera.readthedocs.io/en/release-1.13/api_camera.html) effortlessly and also supports multiple camera modules such as in case of Raspberry Pi 3/3+ compute modules.

### Important: :warning:  
* ***Make sure to [enable Raspberry Pi hardware-specific settings](https://picamera.readthedocs.io/en/release-1.13/quickstart.html) prior using this API.***
* **[[Testing Branch only]](https://github.com/abhiTronix/vidgear#option-3-clone-the-repository) _If you pulled Camera cable out accidentally when running PiGear API in your script, it will now exit safely with `SystemError` to save resources._**

&nbsp;
 
## Importing:
You can import PiGear as follows:
```python
from vidgear.gears import PiGear
```
&nbsp; 

## Usage: :hammer: 
PiGear API supports all tweak parameters and attributes available within [Picamera API](https://picamera.readthedocs.io/en/release-1.13/api_camera.html) which can be applied to the given camera stream through `**options` dictionary when it's being initiated. **The complete example is as follows:**

```python
# import libraries
from vidgear.gears import PiGear
import cv2

options = {"hflip": True, "exposure_mode": "auto", "iso": 800, "exposure_compensation": 15, "awb_mode": "horizon", "sensor_mode": 0} # define tweak parameters

stream = PiGear(resolution=(320, 240), framerate=60, time_delay=1,  logging = True, **options).start() # define various attributes and start the stream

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
1. **`camera_num`**(*integer*):**[[Testing Branch only]](https://github.com/abhiTronix/vidgear#option-3-clone-the-repository)** selects the camera module index that will be used by API. **Its default value is `0` and :warning: shouldn't be altered until unless if you using [Raspberry Pi 3/3+ compute module](https://www.raspberrypi.org/products/compute-module-3/) in your project along with multiple camera modules.**_ Furthermore, Its value can only be greater than zero, otherwise, it will throw `ValueError` for any negative value.
  
2. **`resolution`**(*tuple*): sets the resolution `(width,height)`. Its default value is `(640,480)`. More information [here](https://picamera.readthedocs.io/en/release-1.13/api_camera.html#picamera.PiCamera.resolution).

3. **`framerate`**(integer): sets the framerate.  Its default value is `25`. More information [here](https://picamera.readthedocs.io/en/release-1.13/api_camera.html#picamera.PiCamera.framerate).

4. **`colorspace`**(string): set the colorspace of the video stream. Its default value is `None`. **Check out its detailed Usage [here](https://github.com/abhiTronix/vidgear/wiki/Colorspace-Manipulation#colorspace-manipulation)**

5. **`logging`**(boolean): set this flag to `enable/disable` error logging essential for debugging. Its default value is `False`.

6. **`time_delay`**(int): set the time delay(in seconds) before start reading the frames. This delay is essentially required for the Raspi camera to warm-up. Its default value is `0`.

7. **`**options`**(dict): can be used to tweak any parameter supported by [PiCamera](https://picamera.readthedocs.io/en/release-1.13/api_camera.html) API to the input raspicam video stream. These attributes provide the flexibility to manipulate raspicam video stream various properties `like brightness, saturation, senor_mode, resolution, etc.` easily. **These parameters can be passed using this `**option` dict as follows:**

   ```python
   options = {"hflip": True, "exposure_mode": "auto", "iso": 800, "exposure_compensation": 15, "awb_mode": "horizon", "sensor_mode": 0} 
   ```
   * **All supported `dict` attribute parameters are listed in [PiCamera Docs.](https://picamera.readthedocs.io/en/release-1.13/api_camera.html)**

   * **User-specific additional attributes: [[Testing Branch only]](https://github.com/abhiTronix/vidgear#option-3-clone-the-repository)** A new threaded internal Timer function is introduced in PiGear API to handle any hardware failures/frozen threads robustly. This function will keep active track of the frozen threads and will exit safely if any failure occurs at a particular timeout value. **This timeout can be controlled manually using following `dict` attribute:**

     * **`HWFAILURE_TIMEOUT`(integer/float) [[Testing Branch only]](https://github.com/abhiTronix/vidgear#option-3-clone-the-repository)**  Used to control the maximum time(in seconds) wait before Internal Timer exiting with a `SystemError`. Its value can only be between `1.0`(min) and `10.0`(max) and its default value is `2.0`. It usage is as follows: 
      ```python
      options = {"HWFAILURE_TIMEOUT": 2.5} #to sets timeout to 2.5seconds
      ```


