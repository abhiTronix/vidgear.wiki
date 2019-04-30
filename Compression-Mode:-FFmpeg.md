# Compression Mode: Built upon FFmpeg

When [`compression_mode = True`](https://github.com/abhiTronix/vidgear/wiki/WriteGear-Class#parameters-and-attributes-wrench) is set, WriteGear utilizes [FFmpeg's](https://ffmpeg.org/) powerful encoders to encode and reduce the output to a smaller size, without sacrificing the video quality in this mode. This class provides us silent and flexible control to use all the parameters available within FFmpeg to manipulate the properties (quality, codecs, format, and size, etc.) of output video easily and it robustly handles errors/warnings all along. 

&nbsp; 

## FFmpeg Installation:
WriteGear requires FFmpeg installation for Compression capabilities. ***Follow this [WIKI]() for FFmpeg installation.***

&nbsp; 

## Usage: :hammer: 
### 1. WriteGear Class(Compression Mode) with VidGear Classes: 
WriteGear Class works similar to other Video Capture Gears(like `CamGear`, `PiGear`, `VideoGear`) and therefore can be used in conjunction with any of these classes(Gears) without any problems. The complete example with `compression_mode = True` is as follows:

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

	# write modified frame to writer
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
---
### Important Note: :warning: 
* **In Compression Mode, you can speed up the execution time of WriteGear class by disabling logging (`logging = False`) and tweaking output FFmpeg parameters(i.e. `output_params`). For e.g Using `'-preset: ultrafast' in output_params in case of 'libx264'` encoder. Look at [FFmpeg docs.](https://ffmpeg.org/documentation.html) for such HACKS!**

* **Always use `writer.close()` at the end of the main code. NEVER USE IT INBETWEEN CODE to avoid undesired behavior.**
---


