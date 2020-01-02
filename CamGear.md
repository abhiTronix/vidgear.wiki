<h1 align="center">
  <img src="https://abhitronix.github.io/img/vidgear/vidgear logo.svg" alt="VidGear Logo" width="50%"/>
</h1>

# CamGear API 

_CamGear supports a diverse range of video streams which **can handle/control video stream almost any IP/USB Cameras,  multimedia video file format ([_upto 4k tested_](https://github.com/abhiTronix/vidgear/blob/62f32ad6663c871ec6aa4890ca1b55cd1286511a/vidgear/tests/benchmark_tests/test_benchmark_playback.py#L31-L71)), any network stream URL such as `http(s), rtp, rstp, rtmp, mms, etc.` In addition to this, it also supports live [Gstreamer's RAW pipelines](https://gstreamer.freedesktop.org/documentation/frequently-asked-questions/using.html) and [YouTube video/livestreams URLs](#2-camgear-api-with-live-youtube-pipelining-using-video-url).**_ To implement this, CamGear API provides a flexible, high-level multi-threaded wrapper around `OpenCV's` [VideoCapture API](https://docs.opencv.org/master/d8/dfe/classcv_1_1VideoCapture.html#a57c0e81e83e60f36c83027dc2a188e80) with access almost all of its available [parameters](Supported-CamGear-Input-Parameters) and also employs `pafy` API for seamless [YouTube streaming](#2-camgear-api-with-live-youtube-piplineing-using-video-url). Furthermore, CamGear relies exclusively on [**Threaded Queue mode**](Threaded-Queue-Mode) for ultra-fast, error-free and synchronized frame handling.
&nbsp; 

#### Tips: :bulb:  
* *It is advised to turn logging parameter ON (i.e `logging = True`) on the first run, to easily identify run-time errors!*

* *[Threaded Queue Mode](https://github.com/abhiTronix/vidgear/wiki/Threaded-Queue-Mode) is enabled by default for any Videocapture stream - including Network Streams (_except any Live Hardware Camera Feed/devices_).*

* ***Use `framerate` class variable to [retrieve framerate](https://github.com/abhiTronix/vidgear/wiki/Compression-Mode:-FFmpeg#3-writegearcompression-mode-control-framerate) of the input video stream.***

* ***:warning: CamGear API will throw `RuntimeError` if source provided is invalid!***

&nbsp; 

## Importing:

You can import CamGear as follows:
```python
from vidgear.gears import CamGear
```

&nbsp; 

## Usage: :hammer: 

### 1. Bare-Minimum Example:

```python
# import libraries
from vidgear.gears import CamGear
import cv2

stream = CamGear(source='myvideo.avi').start() # open any valid video stream(for e.g `myvideo.avi` file)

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
# close output window
cv2.destroyAllWindows()
# safely close video stream.
stream.stop()
```

&nbsp; 

### 2. Camgear API with Live Youtube Piplineing using Video URL:

CamGear API also supports Live Youtube Streaming with `y_tube` flag. Just provide the _YouTube Video's URL_ as a string to the `source` attribute, enable [`y_tube`](#parameters-and-attributes-wrench) parameter and enjoy direct YouTube Video Pipelining. Here's how you simply do it:

---

_:warning: Due to a recent bug, If you're using [`opencv-python`](https://pypi.org/project/opencv-python/) instead of [official OpenCV](https://github.com/opencv/opencv), then you must need to install the latest `opencv-python` or `opencv-contrib-python` binaries ([v4.1.1.26 or above](https://github.com/skvark/opencv-python/releases/latest)) on your machine to run this code._ **Install/Update using `pip` as follows:**
```sh
sudo pip3 install -U opencv-python       #or install opencv-contrib-python similarily
```
***For more info., see issue [#14](https://github.com/abhiTronix/vidgear/issues/14) :warning:***

---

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

### 3. CamGear API with Variable Properties:

CamGear API supports various tweak [**parameters and attributes**](https://github.com/abhiTronix/vidgear/wiki/Supported-CamGear-Input-Parameters#supported-camgear-input-parameters-values) available within OpenCV's [`VideoCapture API properties`](https://docs.opencv.org/master/d4/d15/group__videoio__flags__base.html#gaeb8dd9c89c10a5c63c139bf7c4f5704d). These can be applied to stream when it's being initiated. The complete example is as follows:

---
### Important Note: :warning: 
* Remember, not all of the OpenCV parameters are supported by all cameras. Each camera type, from android cameras to USB cameras to professional ones offers a different interface to modify its parameters. Therefore there are many branches in OpenCV code to support as many of them, but of course, not all possible devices are covered and therefore works.

* Therefore, To check parameter values supported by your webcam, you can hook your camera to your Linux machine and use command ***`v4l2-ctl -d 0 --list-formats-ext` (where 0 is the index of the given camera)*** to list the supported video parameters and their values **Or** directly refer to the device corresponding `datasheet`, if available.
---

**Tip :bulb: All the supported parameters can be found in [this Wiki](https://github.com/abhiTronix/vidgear/wiki/Supported-CamGear-Input-Parameters).**

```python
# import libraries
from vidgear.gears import CamGear
import cv2

options = {"CAP_PROP_FRAME_WIDTH ":320, "CAP_PROP_FRAME_HEIGHT":240, "CAP_PROP_FPS ":60} # define tweak parameters foryour stream.

stream = CamGear(source=0, logging = True, **options).start() # To open video stream on first index(i.e. 0) device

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

### 4. Camgear API with Colorspace Manipulation for Video Source:
CamGear API supports [On-the-fly Video Source ColorSpace conversion/manipulation](https://github.com/abhiTronix/vidgear/wiki/Colorspace-Manipulation#colorspace-manipulation-for-video-source). 

- **[See here for its details and complete example](https://github.com/abhiTronix/vidgear/wiki/Colorspace-Manipulation#basic-usage-hammer)**


&nbsp; 

## Parameters and Attributes: :wrench: 
**1. `source`**: take the source value. Its default value is `0`. This attribute can be used to directly input the path of the video. Valid Input can be one of the following:

   ***:warning: `RuntimeError` will be thrown if the `source` value is invalid!***

  * **Index (*integer*):** _Valid index of the connected video device. For e.g `0`, or `1`, or `2` etc. as follows:_
     ```python
     stream = CamGear(source=0).start()
     ```
  * **File_path(*string*):** _Valid path of the video file. For e.g `"/home/foo.mp4"` as follows:_
     ```python
     stream = CamGear(source='/home/foo.mp4').start()
     ```
  * **YouTube Video's URL (*string*):** _Valid Youtube URL as input when YouTube Mode is enabled(*i.e. `y_tube=True`*). For e.g `"https://youtu.be/dQw4w9WgXcQ"` as follows:_
     ```python
     stream = CamGear(source='https://youtu.be/dQw4w9WgXcQ', y_tube =True).start()
     ```
     ***:eyes: See example code [above](#2-camgear-api-with-live-youtube-piplineing-using-video-url)***

  * **Network_Stream_Address(*string*):** _Valid incoming network stream URL such as `http(s), rtp, rstp, rtmp, mms, etc.`. For e.g `'rtsp://192.168.31.163:554/'`as follows:_
     ```python
      stream = CamGear(source='rtsp://192.168.31.163:554/').start()
     ```

  *  **GStreamer Support:** _CamGear API also supports GStreamer Pipeline. Note ***that needs your OpenCV to have been built with GStreamer support***, you can check this with `print(cv2.getBuildInformation())` python command and check output if contains something similar as follows:_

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


**2. `y_tube`** (_boolean_) : enables YouTube Mode, i.e If enabled(`y_tube=True`) API will interpret the given source string as YouTube URL. Its default value is `False`.


**3. `colorspace`** (_string_) : set the colorspace of the video stream. Its default value is `None`. **Check out its detailed Usage [here](https://github.com/abhiTronix/vidgear/wiki/Colorspace-Manipulation#colorspace-manipulation)**


**4. `backend`** (_int_) : set the [backend of the OpenCV's VideoCapture class](https://docs.opencv.org/3.4/d4/d15/group__videoio__flags__base.html#ga023786be1ee68a9105bf2e48c700294d) (*only if specified*). Its value can be for e.g. `backend = cv2.CAP_DSHOW` in case of Direct Show input. Its default value is `0` 

   :bulb: <a align="center"><b>All supported backends are listed [here](https://docs.opencv.org/3.4/d4/d15/group__videoio__flags__base.html#ga023786be1ee68a9105bf2e48c700294d)</b></a>


**5. `**options`** (_dict_) : provides the ability to tweak properties supported by [OpenCV's VideoCapture API properties](https://github.com/abhiTronix/vidgear/wiki/Supported-CamGear-Input-Parameters) for any given input video stream directly. All the [supported parameters](https://github.com/abhiTronix/vidgear/wiki/Supported-CamGear-Input-Parameters) can be passed to CamGear API using this `dict` as follows:

   ```python
   options = {"CAP_PROP_FRAME_WIDTH ":320, "CAP_PROP_FRAME_HEIGHT":240, "CAP_PROP_FPS ":60} 
   ```

   :bulb: **All supported parameters are listed [here](https://github.com/abhiTronix/vidgear/wiki/Supported-CamGear-Input-Parameters).**


**6. `logging`** (_boolean_) : set this flag to `enable/disable` error logging essential for debugging. Its default value is `False`.


**7. `time_delay`** (_integer_) : set the time delay(in seconds) before start reading the frames. This delay is essentially required for the camera to warm-up. Its default value is `0`.

&nbsp; 
