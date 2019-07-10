# CamGear :gear: 

When it comes to Video Processing with Vidgear, CamGear must be the first choice since it provides all-in-one complete multithreaded solution for a diverse range of video streams for obtaining lossless, high-quality and synchronized video frames in real-time with few lines of code. This class targets any common IP/USB Cameras, video multimedia file, network stream url such as `http(s), rtp, rstp, mms, etc.`. In addition to this, it also supports [live Gstreamer raw pipelines](https://gstreamer.freedesktop.org/documentation/frequently-asked-questions/using.html) and [YouTube video urls](https://github.com/abhiTronix/vidgear/wiki/CamGear-Class#2-camgear-class-with-live-youtube-piplineing-using-video-url) directly.

This Class gives us the freedom to exploit almost all the parameters and attributes tweaks available within OpenCV's [`VideoCapture class`](https://docs.opencv.org/master/d4/d15/group__videoio__flags__base.html#gaeb8dd9c89c10a5c63c139bf7c4f5704d) directly.  

Furthermore, this class relies on [**Threaded Queue mode**](https://github.com/abhiTronix/vidgear/wiki/Threaded-Queue-Mode) for ultra-fast, error-free and synchronized frame handling.


#### Notes: :bulb:  
* **It is advised to turn logging parameter ON (i.e `logging = True`) on the first run, to easily identify runtime errors!**
* **[Threaded Queue Mode](https://github.com/abhiTronix/vidgear/wiki/Threaded-Queue-Mode) is enabled by default for any Videocapture stream - including Network Streams (_except any Live Hardware Camera Feed/devices_).**
* **Use `framerate` class variable to retrieve framerate of the input video stream.**

&nbsp; 

## Importing:

You can import this class as follows:
```python
from vidgear.gears import CamGear
```

&nbsp; 

---
### Important Note: :warning: 
* Remember, Not all parameters are supported by all cameras which is one of the most troublesome parts of the OpenCV library. Each camera type, from android cameras to USB cameras to professional ones offer a different interface to modify its parameters. Therefore there are many branches in OpenCV code to support as many of them, but of course, not all possible devices are covered and thereby works.

* Also, To check parameter values supported by your webcam, you can hook your camera to your Linux machine and use command ***`v4l2-ctl -d 0 --list-formats-ext` (where 0 is the index of the given camera)*** to list the supported video parameters and their values **Or** directly refer to the device corresponding `datasheet`, if available.
---

&nbsp; 

## Usage: :hammer: 

### 1. CamGear Class with Variable Properties:
CamGear Class supports various tweak [parameters and attributes](https://github.com/abhiTronix/vidgear/wiki/CamGear-Class#attributes) available within OpenCV's [`VideoCapture class properties`](https://docs.opencv.org/master/d4/d15/group__videoio__flags__base.html#gaeb8dd9c89c10a5c63c139bf7c4f5704d). These can be applied to stream when it's being initiated. The complete example is as follows:
```python
# import libraries
from vidgear.gears import CamGear
import cv2

options = {"CAP_PROP_FRAME_WIDTH ":320, "CAP_PROP_FRAME_HEIGHT":240, "CAP_PROP_FPS ":60} # define tweak parameters

stream = CamGear(source=0, time_delay=1, logging=True, **options).start() # To open video stream on first index(i.e. 0) device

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

### 2. Camgear Class with Live Youtube Piplineing using Video URL:

Starting from Vidgear `version-0.14.0`, it now also **supports Live Youtube Streaming with new [`y_tube`](https://github.com/abhiTronix/vidgear/wiki/CamGear-Class#parameters-and-attributes-wrench) YouTube Mode Flag.** Just provide the _YouTube Video's URL_ as a string to the `source` attribute, enable [`y_tube`](https://github.com/abhiTronix/vidgear/wiki/CamGear-Class#parameters-and-attributes-wrench) Flag of Camgear Class and Enjoy direct YouTube Video Pipelining into OpenCV, therefore enabling us to do Multi-Threaded Video Processing on a YouTube Video directly without downloading it. Here's how you simply do it:

<table align="center"><tr><td>
<h3 align="center">:warning: Important :warning: </h3> 

<b>Kindly Update `youtube-dl` using the command `pip install -U youtube-dl`, if you get similar error as following:</b>

<code>youtube_dl.utils.DownloadError: ERROR: dQw4w9WgXcQ: "token" parameter not in video info for unknown reason; please report this issue on https://yt-dl.org/bug . Make sure you are using the latest version; see  https://yt-dl.org/update  on how to update. Be sure to call youtube-dl with the --verbose flag and include its complete output.</code>

<b>while running the code, given below.</b>
</td></tr></table>

```python
# import libraries
from vidgear.gears import CamGear
import cv2

stream = CamGear(source='https://youtu.be/dQw4w9WgXcQ', y_tube =True,  time_delay=1, logging=True).start() # YouTube Video URL as input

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

## Parameters and Attributes: :wrench: 
1. **`source`**: take the source value. Its default value is `0`. This attribute can be used to directly input the path of the video. Valid Input is one of the following:
   * **Index(*integer*):** Valid index of the video device. For e.g `0` or `1` as follows:
     ```python
     stream = CamGear(source=0).start()
     ```
   * **File_path(*string*):** Valid path of the video file. For e.g `"/home/foo.mp4"` as follows:
     ```python
     stream = CamGear(source='/home/foo.mp4').start()
     ```
   * **YouTube Video's URL (*string*):** set Valid Youtube URL as input when YouTube Mode is enabled(*i.e. `y_tube=True`*). For e.g `"https://youtu.be/dQw4w9WgXcQ"` as follows:
     ```python
     stream = CamGear(source='https://youtu.be/dQw4w9WgXcQ', y_tube =True).start()
     ```
     ***:eyes: See example code [above](https://github.com/abhiTronix/vidgear/wiki/CamGear-Class#2-camgear-class-with-live-youtube-piplineing-using-video-url)***

   * **Network_Stream_Address(*string*):** Incoming Stream Valid Network address. For e.g `'rtsp://192.168.31.163:554/'`as follows:
     ```python
      stream = CamGear(source='rtsp://192.168.31.163:554/').start()
     ```

   *  **GStreamer Support:** CamGear Class also supports GStreamer Pipeline. Note ***that needs your OpenCV to have been built with GStreamer support***, you can check this as follows:

     
      `print(cv2.getBuildInformation())` and check output if contains something similar as follows:

       ```bash
     	 Video I/O:
	      ...
	          GStreamer:                   
	            base:                      YES (ver 1.8.3)
	            video:                     YES (ver 1.8.3)
	            app:                       YES (ver 1.8.3)
	      ...
      ```

      Also finally, be sure videoconvert outputs into BGR format. For example as follows:
       ```python
       stream = CamGear(source='udpsrc port=5000 ! application/x-rtp,media=video,payload=96,clock-rate=90000,encoding-name=H264, ! rtph264depay ! decodebin ! videoconvert ! video/x-raw, format=BGR ! appsink').start()
       ```
2. **`y_tube`**(boolean): enables YouTube Mode, i.e If enabled class will interpret the given source string as YouTube URL. Its default value is `False`.

3. **`colorspace`**(string): set the colorspace of the video stream. Its default value is `None`. **Check out its detailed Usage [here](https://github.com/abhiTronix/vidgear/wiki/Colorspace-Manipulation#colorspace-manipulation)**

4. **`backend`**(int): set the backend of the [OpenCV's VideoCapture class](https://docs.opencv.org/3.4/d8/dfe/classcv_1_1VideoCapture.html#a57c0e81e83e60f36c83027dc2a188e80) (if specified). Its default value is `0`. Its value can be for e.g. `backend = cv2.CAP_DSHOW` in case of Direct Show input. 

   :bulb: <a align="center"><b>All supported backends are listed [here](https://docs.opencv.org/3.4/d4/d15/group__videoio__flags__base.html#ga023786be1ee68a9105bf2e48c700294d)</b></a>

5. **`**options`**(dict): sets all properties supported by [OpenCV's VideoCapture Class properties](https://github.com/abhiTronix/vidgear/wiki/Supported-CamGear-Input-Parameters) to the input video stream in [CamGear Class](https://github.com/abhiTronix/vidgear/wiki/CamGear-Class). These attribute provides the flexibility to manipulate input webcam video stream directly. Parameters can be passed using this `**option`, *allows you to pass keyworded variable length of arguments to CamGear Class as follows*:
   ```python
   options = {"CAP_PROP_FRAME_WIDTH ":320, "CAP_PROP_FRAME_HEIGHT":240, "CAP_PROP_FPS ":60} 
   ```
   :bulb: **All supported parameters are listed [here](https://github.com/abhiTronix/vidgear/wiki/Supported-CamGear-Input-Parameters).**

6. **`logging`**(boolean): set this flag to `enable/disable` error logging essential for debugging. Its default value is `False`.

7. **`time_delay`**(integer): set the time delay(in seconds) before start reading the frames. This delay is essentially required for the camera to warm-up. Its default value is `0`.
