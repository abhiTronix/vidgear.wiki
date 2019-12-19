<h1 align="center">
  <img src="https://abhitronix.github.io/img/vidgear/vidgear logo.svg" alt="VidGear Logo" width="50%"/>
</h1>

# Non-Compression Mode: Built upon OpenCV VideoWriter Class

When [**`compression_mode = False`**](https://github.com/abhiTronix/vidgear/wiki/WriteGear#parameters-and-attributes-wrench) is set, WriteGear utilizes basic OpenCV's inbuilt [**VideoWriter class**]([opencv-writer]:https://docs.opencv.org/master/dd/d9e/classcv_1_1VideoWriter.html#ad59c61d8881ba2b2da22cff5487465b5) in this mode. This class also supports parameters/properties supported OpenCV VideoWriter API, but this mode lacks the ability to control output quality and other important features like `lossless video compression, audio encoding, etc` which are available with [Compression Mode](https://github.com/abhiTronix/vidgear/wiki/Compression-Mode:-FFmpeg) only.

&nbsp; 

### Warning: :warning: 
* _**DO NOT feed frames to WriteGear with different dimensions or channels, otherwise WriteGear will exit with `ValueError`.**_
* ***In case WriteGear class fails to detect valid FFmpeg executables on your system(*even if Compression Mode is enabled*), it automatically fallbacks to this(Non-Compression) Mode.***


&nbsp; 

## Output Parameters(Non-Compression-Mode Only):
WriteGear provides us flexible control over its output, hence we can easily manipulate the properties (codecs, format, and size, etc.). To provide this functionality, WriteGear contains `**output_param` dictionary parameter, which accepts parameters supported by [OpenCV's VideoWriter API]([opencv-writer]:https://docs.opencv.org/master/dd/d9e/classcv_1_1VideoWriter.html#ad59c61d8881ba2b2da22cff5487465b5) which can be passed as follows:

#### 1. Usage:
   *For example, To use [`MJPG`](http://www.fourcc.org/mjpg/) as FOURCC within WriteGear, we can pass parameters as following to produce output video:*

```python
output_params = {"-fourcc":"MJPG", "-fps": 30} 
```
and then pass this dictionary to WriteGear as [this example](https://github.com/abhiTronix/vidgear/wiki/Non-Compression-Mode:-OpenCV#1-writegear-apinon-compression-mode-with-vidgear-gears).

----

#### Important :warning:: 

* *Read [FOURCC docs](http://www.fourcc.org/codecs.php) carefully, before passing any values to `output_param`, Otherwise wrong values may result in Error or no output at all.*

* *Furthermore, Remember not all the [FOURCC](http://www.fourcc.org/codecs.php) and extensions are compatible and supported by OpenCV VideoWriter Class. You’ll need to try different combinations of FourCC and file extensions. Furthermore, OpenCV does not return any helpful error messages regarding this problem, so it’s pretty much based on trial and error.*

----

#### 2. Supported FOURCC and Parameters:

  1. **FOURCC:** It is a 4-character code of codec used to compress the frames. All List of codes can be obtained at Video Codecs by [**FOURCC**](http://www.fourcc.org/codecs.php) page, But remember we **CAN NOT** manipulate its compression properties as possible with [Compression Mode(FFmpeg)](https://github.com/abhiTronix/vidgear/wiki/Compression-Mode:-FFmpeg).

  2. **Parameters:**  Only a Limited number of parameters are supported by WriteGear Class, which are as follows:

     | *Parameters* | *Description* |
     |:-----------:|:-------------:|
     |`-fourcc`|4-character code of codec used to compress the frames|
     |`-fps`| set the framerate of output video(*If not provided, its value is equal to input video*)|
     |`-backend`|In case of multiple backends, this parameter allows us to specify API backends to use. Its valid values are `CAP_FFMPEG` or `CAP_GSTREAMER`(if enabled)  |
     |`-color`|If it is not zero(0), the encoder will expect and encode color frames, otherwise it will work with grayscale frames (the flag is currently supported on Windows only).|

     ***Note: `-height` and `-width` parameter are no longer supported and are automatically derived from the input data.*** 

&nbsp;

## Basic Usage(Non-Compression Mode Only) :hammer:

### 1. WriteGear Bare-Minimum example(Non-Compression Mode):
```python
from vidgear.gears import VideoGear
from vidgear.gears import WriteGear
import cv2

stream = VideoGear(source=0).start() #Open live webcam video stream on first index(i.e. 0) device

writer = WriteGear(output_filename = 'Output.mp4', compression_mode = False) #Define writer 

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
---
### Important Note: :warning: 

* **Always use `writer.close()` at the end of the main code. NEVER USE IT INBETWEEN CODE to avoid undesired behavior.**
---

&nbsp; 

## Advanced Usage(Non-Compression Mode Only): :hammer_and_wrench: 

### 1. WriteGear API(Non-Compression Mode) with VidGear Gears: 
WriteGear can be used in conjunction with any of Video Capture Gears(APIs) without any problems. The complete example with `compression_mode = False` is as follows:

```python
# import libraries
from vidgear.gears import VideoGear
from vidgear.gears import WriteGear
import cv2


options = {"CAP_PROP_FRAME_WIDTH":640, "CAP_PROP_FRAME_HEIGHT":480, "CAP_PROP_FPS ":30} # define tweak parameters for video source

output_params = {"-fourcc":"MJPG", "-fps": 30} #define OpenCV tweak parameters for writer


stream = VideoGear(source=0, time_delay=1, logging=True, **options).start() #Open live webcam video stream on first index(i.e. 0) device

writer = WriteGear(output_filename = 'Output.mp4', compression_mode = False, logging = True, **output_params) #Define writer with output filename 'Output.mp4' 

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

### 2. WriteGear Class(Non-Compression Mode) with OpenCV directly: 
You can use WriterGear directly with any Video Processing library (For e.g OpenCV itself). The complete example with `compression_mode = False` is as follows:

```python
# import libraries
from vidgear.gears import WriteGear
import cv2

output_params = {"-fourcc":"MJPG", "-fps": 30}

stream = cv2.VideoCapture(0) #Open live webcam video stream on first index(i.e. 0) device

writer = WriteGear(output_filename = 'Output.mp4', compression_mode = False, logging = True, **output_params) #Define writer with output filename 'Output.mp4' 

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


