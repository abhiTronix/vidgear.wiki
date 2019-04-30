# WriteGear Class :gear: 

`WriteGear` contains advanced tools that enable High-Speed Lossless Video Encoding with Compression capabilities within Vidgear. This class basically pipelines, processes, encodes and finally writes video frames into a valid Video File. It operates in the following two modes:

1. **In Compression Mode:** WriteGear utilizes [**FFmpeg**](https://ffmpeg.org/)(_a powerful tool that can do almost anything you can imagine with multimedia files_) powerful encoders to encode and reduce the output to a smaller size, without sacrificing the video quality in this mode. This class provides us silent and flexible control to use all the parameters available within FFmpeg to manipulate the properties (`quality, codecs, format, and size, etc.`) of output video easily and it robustly handles errors/warnings all along. **Check out this Mode's more detailed Usage [here]().**

2. **In Non-Compression Mode:** WriteGear utilizes basic OpenCV's inbuilt [**VideoWriter class**](https://docs.opencv.org/3.4/d8/dfe/classcv_1_1VideoCapture.html) in this mode. It also similarly supports parameters/properties manipulation of OpenCV VideoWriter, but this mode lacks the ability to compress video while encoding. **Check out this Mode's more detailed Usage [here]().**

---

### Warning: :warning: 
* **``` In case WriteGear class fails to detect valid FFmpeg executables on your system(even if Compression Mode is enabled), it can automatically fallbacks to Non-Compression Mode.```**

* **Follow this [WIKI Page](https://pypi.org/project/pafy/) for FFmpeg installation.**
---

&nbsp; 

## Importing:

You can import this class as follows:
```python
from vidgear.gears import WriteGear
```

&nbsp; 

## Usage: :hammer: 
### 1. WriteGear Class(Compression Mode):
[**See here for details and complete example**]()

### 2. WriteGear Class(Non-Compression Mode):
[**See here for details and complete example**]()

### 3. WriteGear Class(Compression Mode) with VidGear Classes: 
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
### 4. WriteGear Class(Compression Mode) with OpenCV directly: 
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

&nbsp; 

## Parameters and Attributes: :wrench: 

1. **`output_filename`**(string): sets the output Video filename. It's Valid Inputs are:
      * **path**: Valid path of the directory to save the output video file. In this case, the `WriteGear` class will automatically assign a unique filename (with a default extension i.e.`.mp4`).  
      * **filename**(*with/without path*): Valid filename(with valid extension) of the output video file. 
    ----

    :stop_button: **Note: Make sure to provide valid _filename_ with valid _file-extension_ based on encoder(_in case of FFmpeg_)/ FOURCC(_in case of OpenCV_) whichever being currently in use.**

    ----

2. **`compression_mode`**(boolean): enables/disables Video Compression Mode, i.e If enabled(means Compression Mode) WriteGear class will utilize the FFmpeg installed/given executables to encode output video and if disabled(means Non-Compression Mode) OpenCV's VideoWriter Class will be used. Its default value is True.

3. **`custom_ffmpeg`**(string): (if specified) sets the custom path/directory where the `Custom FFmpeg executables` are located and works only in Compression Mode.

   ---

   :stop_button: **Note: It is compulsory to provide custom binaries on a `Windows Machine`, otherwise this class with automatically download and extract suitable Static FFmpeg binaries to Temporary directory.**

   ---

4. **`**output_params`**(dict): sets all properties supported by FFmpeg(in Compression Mode)/ OpenCV's VideoWriter(in Non-Compression Mode) properties to the input video stream in CamGear Class. All the valid User-defined FFmpeg/OpenCV's VideoWriter output video file parameters/properties manipulation is currently supported. This attribute provides the flexibility to manipulate output video directly. In addition, other [special attributes]() to manipulate WriteGear inbuilt properties are also supported. 

   :eye_speech_bubble:  **All supported parameters details and their usage is depicted in the following links:**

   * [For Compression Mode]()
   * [For Non-Compression Mode]()

5. **`logging`**(boolean): set this flag to `enable/disable` error logging essential for debugging. Its default value is `False`.




