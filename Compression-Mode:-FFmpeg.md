<h1 align="center">
  <img src="https://abhitronix.github.io/img/vidgear/vidgear logo.svg" alt="VidGear Logo" width="50%"/>
</h1>

# Compression Mode: Built upon FFmpeg

When [**`compression_mode = True`**](https://github.com/abhiTronix/vidgear/wiki/WriteGear#parameters-and-attributes-wrench) is set(*its default value is also `True`*), WriteGear utilizes various [**FFmpeg's**](https://ffmpeg.org/) tools that allow us to do almost anything you can imagine with multimedia files and with FFmpeg itself. For example, this mode can be used to reduce the output to a smaller size, without sacrificing the video quality, encoding audio and video together, etc. Furthermore, WriteGear allows us to exploit almost all available parameters(_`framerate, bitrate, codecs, format, and size, etc.`_) supported by FFmpeg, effortlessly and flexibly and while doing that it robustly handles errors/warnings all along very quietly.

_**Warning: :warning: DO NOT feed frames to WriteGear with different dimensions or channels, otherwise WriteGear will exit with `ValueError`.**_

&nbsp; 

&nbsp; 

## FFmpeg Installation:
* *WriteGear must requires FFmpeg installation for Compression capabilities.* ***Follow this [WIKI](https://github.com/abhiTronix/vidgear/wiki/FFmpeg-Installation) for FFmpeg installation.***

* ***Warning: :warning: In case WriteGear fails to detect valid FFmpeg executables on your system(*even if Compression Mode is enabled*), it can automatically fallbacks to [Non-Compression Mode](https://github.com/abhiTronix/vidgear/wiki/Non-Compression-Mode:-OpenCV).***

&nbsp; 

&nbsp;

## Output Parameters(Compression-Mode Only):
WriteGear allows us to exploit almost all available parameters(_`framerate, bitrate, codecs, format, and size, etc.`_) supported by FFmpeg, effortlessly and flexibly. To provide this functionality, `WriteGear` contains `**output_param` dictionary parameter, in which the desired FFmpeg Parameters can be passed as follows:

### 1. Usage:
   *For example, To use H.264 for producing a high-quality video using the encoder x264, we can tweak its parameters as following to produce lossless output video:  (See [H.264 FFmpeg docs](https://trac.ffmpeg.org/wiki/Encode/H.264) for more information on these parameters)*

  ```python
   output_params = {"-vcodec":"libx264", "-crf": 0, "-preset": "fast", "-tune": "zerolatency"} 
  ```
  and then pass this dictionary to WriteGear as [**this example**](https://github.com/abhiTronix/vidgear/wiki/Compression-Mode:-FFmpeg#1-writegear-apicompression-mode-with-vidgear-gears)

----

  **Important :warning::** *Read [FFmpeg Docs](https://ffmpeg.org/documentation.html) carefully, before passing any values to `output_param`, Otherwise wrong values may result in undesired Errors.*

----

### 2. Supported Encoders and Parameters:


  1. **Supported Encoders:** All encoders that are installed on your machine with FFmpeg are currently supported by WriteGear. To check available encoders type this command in your terminal:
     ```sh
     ffmpeg -encoders #use instead `ffmpeg.exe -encoders` on windows
     ``` 
  2. **Supported Parameters:**
      * **FFmpeg inbuilt parameters:** These are parameters that are based on encoder in use, so if encoder in use has that parameter you can use it directly as [above](https://github.com/abhiTronix/vidgear/wiki/Compression-Mode:-FFmpeg#1-usage). Kindly check [FFmpeg Docs](https://ffmpeg.org/documentation.html) for such parameters.
      * **Special WriteGear parameters:** These are special parameters to manipulate WriteGear's internal properties:
          * **`-ffmpeg_download_path`**: specify this parameter in `output_params`, in order to set a custom directory for downloading FFmpeg Static Binaries(_in Windows Only_) during [Auto-Installation](https://github.com/abhiTronix/vidgear/wiki/FFmpeg-Installation#a-auto-installation-recommended-approach). Otherwise, these binaries will autosave to the default Temporary directory(for e.g. `C:/User/temp`). Usage example: 
            ```python
            output_params = {"-ffmpeg_download_path": "C:/User/foo"}
            ```

          * **`-input_framerate`**: this parameter sets the constant framerate of the incoming frames. Therefore if you want to control/change the framerate of the output you can easily set this parameter. *See a working example [below](https://github.com/abhiTronix/vidgear/wiki/Compression-Mode:-FFmpeg#3-writegearcompression-mode-control-framerate)*.
          
          * **`-output_dimensions`**: this parameter sets the dimensions(*size/scale/resolution*) of the output video. It's value can either be a **tuple** => `(width,height)` or a **list** => `[width, height]`. 
          For example: 
            ```python
            output_params = {"-output_dimensions": (1280,720)} #to produce a 1280x720 resolution/scale output video
            ```

&nbsp;

&nbsp;

## Basic Usage(Compression-Mode Only) :hammer:

### 1. WriteGear Bare-Minimum example(Compression Mode):
```python
from vidgear.gears import VideoGear
from vidgear.gears import WriteGear
import cv2

stream = VideoGear(source=0).start() #Open live webcam video stream on first index(i.e. 0) device

writer = WriteGear(output_filename = 'Output.mp4') #Define writer 

# infinite loop
while True:
	
	frame = stream.read()
	# read frames

	# check if frame is None
	if frame is None:
		#if True break the infinite loop
		break
	

	# do something with frame here

	# write frame to writer
        writer.write(frame) 
       
        # Show output window
	cv2.imshow("Output Frame", frame)

	key = cv2.waitKey(1) & 0xFF
	# check for 'q' key-press
	if key == ord("q"):
		#if 'q' key-pressed break out
		break

cv2.destroyAllWindows()
# close output window

stream.stop()
# safely close video stream
writer.close()
# safely close writer
```
&nbsp; 

### 2. WriteGear(Compression Mode) with RGB Mode: 
The `write` function contains **RGB Mode** which specifies that incoming frames are of RGB format(instead of default BGR). Here's an example:

```python
from vidgear.gears import VideoGear
from vidgear.gears import WriteGear
import cv2

stream = VideoGear(source=0).start() #Open live webcam video stream on first index(i.e. 0) device

writer = WriteGear(output_filename = 'Output.mp4') #Define writer 

# infinite loop
while True:
	
	frame = stream.read()
	# read frames

	# check if frame is None
	if frame is None:
		#if True break the infinite loop
		break
	

	# do something with frame here
	frame_rgb = frame[:,:,::-1] #rgb frame

	# write RGB frame to writer
	writer.write(frame_rgb, rgb_mode = True) #activate RGB Mode
	   
	# Show output window
	cv2.imshow("Output Frame", frame)

	key = cv2.waitKey(1) & 0xFF
	# check for 'q' key-press
	if key == ord("q"):
		#if 'q' key-pressed break out
		break

cv2.destroyAllWindows()
# close output window

stream.stop()
# safely close video stream
writer.close()
# safely close writer
```
&nbsp; 

### 3. WriteGear(Compression Mode) control FrameRate: 
The WriteGear contains [`-input_framerate`](https://github.com/abhiTronix/vidgear/wiki/Compression-Mode:-FFmpeg#2-supported-encoders-and-parameters) **Special WriteGear parameter** which allow us to control/set constant framerate of output video. Here's an example:

*In this code, we will retrieve framerate from input CamGear videostream and set it as `-input_framerate` parameter on WriteGear*

```python
from vidgear.gears import CamGear
from vidgear.gears import WriteGear
import cv2


stream = CamGear(source=0).start() #Open live webcam video stream on first index(i.e. 0) device

# retrieve framerate from input stream and pass it to `-input_framerate` output parameter
output_params = {"-input_framerate":stream.framerate}

writer = WriteGear(output_filename = 'Output.mp4', **output_params) #Define writer 

# infinite loop
while True:
	
	frame = stream.read()
	# read frames

	# check if frame is None
	if frame is None:
		#if True break the infinite loop
		break
	

	# do something with frame here

	# write frame to writer
        writer.write(frame) 
       
        # Show output window
	cv2.imshow("Output Frame", frame)

	key = cv2.waitKey(1) & 0xFF
	# check for 'q' key-press
	if key == ord("q"):
		#if 'q' key-pressed break out
		break

cv2.destroyAllWindows()
# close output window

stream.stop()
# safely close video stream
writer.close()
# safely close writer
```
&nbsp; 

---
### Important Note: :warning: 
* **In Compression Mode, you can speed up the execution time of WriteGear by disabling logging (`logging = False`) and tweaking output FFmpeg parameters(i.e. `output_params`). For e.g Using `'-preset: ultrafast' in output_params in case of 'libx264'` encoder. Look at [FFmpeg docs.](https://ffmpeg.org/documentation.html) for such HACKS!**

* **Always use `writer.close()` at the end of the main code. NEVER USE IT INBETWEEN CODE to avoid undesired behavior.**
---

&nbsp; 

&nbsp;

## Advanced Usage(Compression-Mode Only): :hammer_and_wrench: 

### 1. Use hardware encoders with WriteGear API(Compression Mode):

By default, WriteGear API uses **`libx264` encoder** when no **`-vcodec`** parameter value is passed in [**output_param**](https://github.com/abhiTronix/vidgear/wiki/Compression-Mode:-FFmpeg#1-usage) dict. But you can change encoder to your suitable type by using this parameter. In addition to this, you can also specify the additional properties/features of your device/hardware GPU easily as **follows:** 


_In this example, we will use `h264_vaapi` hardware encoder and optionally specify our device hardware (i.e. `'-vaapi_device':'/dev/dri/renderD128'`) and other features such as `'-vf':'format=nv12,hwupload'` in output_param dict._ 


&nbsp;

---

**:warning: But first, remember to check if your FFmpeg is compiled with VAAPI encoders support by executing following command in your terminal:**

```sh
ffmpeg  -hide_banner -encoders | grep vaapi 

 V..... h264_vaapi           H.264/AVC (VAAPI) (codec h264)
 V..... hevc_vaapi           H.265/HEVC (VAAPI) (codec hevc)
 V..... mjpeg_vaapi          MJPEG (VAAPI) (codec mjpeg)
 V..... mpeg2_vaapi          MPEG-2 (VAAPI) (codec mpeg2video)
 V..... vp8_vaapi            VP8 (VAAPI) (codec vp8)
```

---

&nbsp;

#### Example Code:

```python
# import libraries
from vidgear.gears import VideoGear
from vidgear.gears import WriteGear
import cv2

#define FFmpeg parameters for writer
output_params = {'-vcodec': 'h264_vaapi', '-vaapi_device':'/dev/dri/renderD128', '-vf':'format=nv12,hwupload'} 

#Open live webcam video stream on first index(i.e. 0) device
stream = VideoGear(source=0, logging=True).start() 

#Define writer with output filename 'Output.mp4'
writer = WriteGear(output_filename = 'Output.mp4', compression_mode = True, logging = True, **output_params)  

# infinite loop
while True:
	
	frame = stream.read()
	# read frames

	# check if frame is None
	if frame is None:
		#if True break the infinite loop
		break
	

	# {do something with frame here}
        gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)

	# write a modified frame to writer
        writer.write(gray) 
       
        # Show output window
	cv2.imshow("Output Frame", frame)

	key = cv2.waitKey(1) & 0xFF
	# check for 'q' key-press
	if key == ord("q"):
		#if 'q' key-pressed break out
		break

cv2.destroyAllWindows()
# close output window

stream.stop()
# safely close video stream
writer.close()
# safely close writer
```

&nbsp; 


### 2. WriteGear API(Compression Mode) with other Gears: 
WriteGear can be used in conjunction with any Gears easily. The example with `compression_mode = True` is as follows:

```python
# import libraries
from vidgear.gears import VideoGear
from vidgear.gears import WriteGear
import cv2


options = {"CAP_PROP_FRAME_WIDTH":640, "CAP_PROP_FRAME_HEIGHT":480, "CAP_PROP_FPS ":30} # define tweak parameters for video source

output_params = {"-vcodec":"libx264", "-crf": 0, "-preset": "fast"} #define (Codec,CRF,preset) FFmpeg tweak parameters for writer


stream = VideoGear(source=0, logging=True, **options).start() #Open live webcam video stream on first index(i.e. 0) device

writer = WriteGear(output_filename = 'Output.mp4', compression_mode = True, logging = True, **output_params) #Define writer with output filename 'Output.mp4' 

# infinite loop
while True:
	
	frame = stream.read()
	# read frames

	# check if frame is None
	if frame is None:
		#if True break the infinite loop
		break
	

	# {do something with frame here}
        gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)

	# write a modified frame to writer
        writer.write(gray) 
       
        # Show output window
	cv2.imshow("Output Frame", frame)

	key = cv2.waitKey(1) & 0xFF
	# check for 'q' key-press
	if key == ord("q"):
		#if 'q' key-pressed break out
		break

cv2.destroyAllWindows()
# close output window

stream.stop()
# safely close video stream
writer.close()
# safely close writer
```
&nbsp; 

### 3. WriteGear API(Compression Mode) with OpenCV directly: 
You can use WriterGear directly with any Video Processing library (_For e.g OpenCV itself_). The example with `compression_mode = True` is as follows:

```python
# import libraries
from vidgear.gears import WriteGear
import cv2

output_params = {"-vcodec":"libx264", "-crf": 0, "-preset": "fast"} #define (Codec,CRF,preset) FFmpeg tweak parameters for writer

stream = cv2.VideoCapture(0) #Open live webcam video stream on first index(i.e. 0) device

writer = WriteGear(output_filename = 'Output.mp4', compression_mode = True, logging = True, **output_params) #Define writer with output filename 'Output.mp4' 

# infinite loop
while True:
	
	(grabbed, frame) = stream.read()
	# read frames

	# check if frame empty
	if not grabbed:
		#if True break the infinite loop
		break
	

	# {do something with frame here}
        gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)

	# write a modified frame to writer
        writer.write(gray) 
       
        # Show output window
	cv2.imshow("Output Frame", frame)

	key = cv2.waitKey(1) & 0xFF
	# check for 'q' key-press
	if key == ord("q"):
		#if 'q' key-pressed break out
		break

cv2.destroyAllWindows()
# close output window

stream.release()
# safely close video stream
writer.close()
# safely close writer
```


