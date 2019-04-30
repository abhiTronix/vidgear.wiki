# WriterGear Class :gear: 

`WriteGear` contains advanced tools that enable High-Speed Lossless Video Encoding with Compression capabilities within Vidgear. This class basically pipelines, processes, encodes and finally writes video frames into a valid Video File. It operates in the following two modes:

1. **In Compression Mode:** WriteGear utilizes [**FFmpeg**](https://ffmpeg.org/)(_a powerful tool that can do almost anything you can imagine with multimedia files_) powerful encoders to encode and reduce the output to a smaller size, without sacrificing the video quality  in this mode. This class provide us silent and flexible control to use all the parameters available within FFmpeg to manipulate the properties (`quality, codecs, format, and size, etc.`) of output video easily and it robustly handles errors/warnings all along. **Check out this Mode's more detailed Usage [here]().**

2. **In Non-Compression Mode:** WriteGear utilizes basic OpenCV's inbuilt [**VideoWriter class**](https://docs.opencv.org/3.4/d8/dfe/classcv_1_1VideoCapture.html) in this mode. It also similarly supports parameters/properties manipulation of OpenCV VideoWriter, but this mode lacks the ability to compress video while encoding. **Check out this Mode's more detailed Usage [here]().**

---

### Warning: :warning: 
* **`In case WriteGear class fails to detect valid FFmpeg executables on your system(even if Compression Mode is enabled), it can automatically fallbacks to Non-Compression Mode.`**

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

### 3. WriteGear Class(Compression Mode) with `VideoGear` Class: 
WriterGear Class works similar to other Video Capture Gears(like CamGear, PiGear) and therefore can be used in conjunction with any of the VidGear's Video Capture Gears(like CamGear, PiGear, and VideoGear) without any problems. The complete example is as follows:

```python
# import libraries
from vidgear.gears import VideoGear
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
---
### Important Note: :warning: 
* **In Compression Mode, you can speed up the execution time of WriteGear class by disabling logging and tweaking output parameter. For e.g Using `-preset: ultrafast` in output_params**

* **Always use `writer.close()` at the end of the main code. NEVER USE IT INBETWEEN CODE to avoid undesired behavior.**
---

&nbsp; 

## Parameters and Attributes: :wrench: 

1. **`output_filename`**(string): sets the output Video filename. It's Valid Inputs are:
      * **path**: Valid path of the directory to save the output video file. In this case, the `WriterGear` class will automatically assign a unique filename (with a default extension i.e.`.mp4`).  
      * **filename**(*with/without path*): Valid filename(with valid extension) of the output video file. 
    ----

    **Note: Make sure to provide valid _filename_ with valid _file-extension_ based on encoder(in case of FFmpeg)/fourcc(in case of OpenCV) whichever being currently in use.**

    ----

2. **`y_tube`**(boolean): enables YouTube Mode, i.e If enabled class will interpret the given source string as YouTube URL. Its default value is `False`.

3. **`colorspace`**(string): set the colorspace of the video stream. Its default value is `None`. **Check out its detailed Usage [here](https://github.com/abhiTronix/vidgear/wiki/Colorspace-Manipulation#colorspace-manipulation)**

4. **`backend`**(int): set the backend of the [OpenCV's VideoCapture class](https://docs.opencv.org/3.4/d8/dfe/classcv_1_1VideoCapture.html#a57c0e81e83e60f36c83027dc2a188e80) (if specified). Its default value is `0`. Its value can be for e.g. `backend = cv2.CAP_DSHOW` in case of Direct Show input. 

   <a align="center"><b>All supported backends are listed [here](https://docs.opencv.org/3.4/d4/d15/group__videoio__flags__base.html#ga023786be1ee68a9105bf2e48c700294d)</b></a>

5. **`**options`**(dict): sets all properties supported by [OpenCV's VideoCapture Class properties](https://docs.opencv.org/3.4/d4/d15/group__videoio__flags__base.html#gaeb8dd9c89c10a5c63c139bf7c4f5704d) to the input video stream in [CamGear Class](https://github.com/abhiTronix/vidgear/wiki/CamGear-Class). These attribute provides the flexibility to manipulate input webcam video stream directly. Parameters can be passed using this `**option`, *allows you to pass keyworded variable length of arguments to CamGear Class as follows*:
   ```python
   options = {"CAP_PROP_FRAME_WIDTH ":320, "CAP_PROP_FRAME_HEIGHT":240, "CAP_PROP_FPS ":60} 
   ```
   **All supported parameters are listed [here](https://github.com/abhiTronix/vidgear/wiki/Supported-CamGear-**options-parameters#supported-camgear-options-parameters).**

6. **`logging`**(boolean): set this flag to `enable/disable` error logging essential for debugging. Its default value is `False`.

7. **`time_delay`**(integer): set the time delay(in seconds) before start reading the frames. This delay is essentially required for the camera to warm-up. Its default value is `0`.



