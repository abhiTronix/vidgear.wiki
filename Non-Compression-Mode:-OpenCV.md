# Non-Compression Mode: Built upon OpenCV VideoWriter Class

When [`compression_mode = False`](https://github.com/abhiTronix/vidgear/wiki/WriteGear-Class#parameters-and-attributes-wrench) is set, WriteGear utilizes basic OpenCV's inbuilt [VideoWriter Class](https://docs.opencv.org/3.4.3/dd/d9e/classcv_1_1VideoWriter.html) in this mode. This mode also supports parameters/properties manipulation of OpenCV VideoWriter, but this mode lacks the ability to manipulate video compression while encoding.

---

**Warning: :warning: ``` In case WriteGear class fails to detect valid FFmpeg executables on your system(even if Compression Mode is enabled), it can automatically fallbacks to Non-Compression Mode.```**

---

&nbsp; 

## Output Parameters(Non-Compression-Mode Only):
WriteGear provides us flexible control over its output, hence we can easily manipulate the properties (quality, codecs, format, and size, etc.) of output video easily. To provide this functionality, `WriteGear` contains `output_param` dictionary attribute, in which the required [OpenCV VideoWriter Parameters](https://docs.opencv.org/3.4.3/dd/d9e/classcv_1_1VideoWriter.html#ad59c61d8881ba2b2da22cff5487465b5) can be passed using this `**output_param` address, allows us to pass the keyworded variable length of arguments to WriteGearGear Class as follows:

#### 1. Usage:
   *For example, To use [`MJPG`](http://www.fourcc.org/mjpg/) as FOURCC within WriteGear, we can pass parameters as following to produce output video:*

```python
output_params = {"-fourcc":"MJPG", "-fps": 30} 
```
and then pass this dictionary to WriteGear class as [this example]().

----

#### Important :warning:: 

* **Read [FOURCC docs](http://www.fourcc.org/codecs.php) carefully, before passing any values to `output_param`, Otherwise wrong values may result in Error.**

* **Furthermore, Remember not all the [FOURCC](http://www.fourcc.org/codecs.php) and extensions are supported by OpenCV VideoWriter Class. You’ll need to try different combinations of FourCC and file extensions. Furthermore, OpenCV does not return any helpful error messages regarding this problem, so it’s pretty much based on trial and error.**

----

#### 2. Supported FOURCC and Parameters:

  1. **FOURCC:** It is a 4-character code of codec used to compress the frames. All List of codes can be obtained at Video Codecs by [**FOURCC**](http://www.fourcc.org/codecs.php) page, But remember we cannot manipulate its compression properties as possible with [Compression Mode(FFmpeg)](https://github.com/abhiTronix/vidgear/wiki/Compression-Mode:-FFmpeg).

  2. **Parameters:**  Only a Limited number of parameters are supported WriteGear Class, which are as follows:

     |*Parameter*|*Description*|
     |-----------|-------------|
     |`-fourcc`||
     |`-fps`||

      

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

### 2. WriteGear(Compression Mode) with RGB Mode: 
The `write` function contains **RGB Mode** which specifies that incoming frames are of RGB format(instead of default BGR). Here's an example:

```python

from vidgear.gears import VideoGear
from vidgear.gears import WriteGear
import cv2


options = {"CAP_PROP_FRAME_WIDTH":640, "CAP_PROP_FRAME_HEIGHT":480, "CAP_PROP_FPS ":30} # define tweak parameters for video source

stream = VideoGear(source=0, time_delay=1, logging=True, **options).start() #Open live webcam video stream on first index(i.e. 0) device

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
        writer.write(frame_rgb, rgb_mode =True) #activate RGB Mode
       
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
* **In Compression Mode, you can speed up the execution time of WriteGear class by disabling logging (`logging = False`) and tweaking output FFmpeg parameters(i.e. `output_params`). For e.g Using `'-preset: ultrafast' in output_params in case of 'libx264'` encoder. Look at [FFmpeg docs.](https://ffmpeg.org/documentation.html) for such HACKS!**

* **Always use `writer.close()` at the end of the main code. NEVER USE IT INBETWEEN CODE to avoid undesired behavior.**
---

&nbsp; 

## Advanced Usage(Compression-Mode Only): :hammer_and_wrench: 


### 1. WriteGear Class(Compression Mode) with VidGear Classes: 
WriteGear can be used in conjunction with any of Video Capture Gears(like `CamGear`, `PiGear`, `VideoGear`) classes(Gears) without any problems. The complete example with `compression_mode = True` is as follows:

```python
# import libraries
from vidgear.gears import VideoGear
from vidgear.gears import WriteGear
import cv2


options = {"CAP_PROP_FRAME_WIDTH":640, "CAP_PROP_FRAME_HEIGHT":480, "CAP_PROP_FPS ":30} # define tweak parameters for video source

output_params = {"-vcodec":"libx264", "-crf": 0, "-preset": "fast"} #define (Codec,CRF,preset) FFmpeg tweak parameters for writer


stream = VideoGear(source=0, time_delay=1, logging=True, **options).start() #Open live webcam video stream on first index(i.e. 0) device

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
### 2. WriteGear Class(Compression Mode) with OpenCV directly: 
You can use WriterGear directly with any Video Processing library (For e.g OpenCV itself). The complete example with `compression_mode = True` is as follows:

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
	if not is grabbed:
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
### 3. WriteGear Class(Compression Mode) with Reset Function: 
WriterGear contains Reset Function `reset()` which resets the Initialization Process - meaning that if you want to write a new video with the same name but with different frames, frame-size and frame-channels than previous, then you can call this function at any instant inside the loop. 

For example, let's assume we want to record grayscale video when `w` key is pressed, Here's the code:

```python
from vidgear.gears import VideoGear
from vidgear.gears import WriteGear
import cv2


options = {"CAP_PROP_FRAME_WIDTH":640, "CAP_PROP_FRAME_HEIGHT":480, "CAP_PROP_FPS ":30} # define tweak parameters for video source

stream = VideoGear(source=0, time_delay=1, logging=True, **options).start() #Open live webcam video stream on first index(i.e. 0) device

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

	# write the frame to writer
        writer.write(frame) 
       
        # Show output window
	cv2.imshow("Output Frame", frame)

	key = cv2.waitKey(1) & 0xFF
        # check for 'w' key-press
	if key == ord("w"):
                stream.color_space = cv2.COLOR_BGR2GRAY #change stream colorspace to gray (See Vidgear's Colorspace Manipulation Wiki)
		#if 'w' key-pressed reset the writer
		stream.reset()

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


