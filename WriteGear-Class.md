# WriteGear Class :gear: 

`WriteGear` contains advanced tools that enable High-Speed Lossless Video Encoding with Compression capabilities within Vidgear. This class basically pipelines, processes, encodes and finally writes video frames into a valid Video File. It operates in the following two modes:

1. **In Compression Mode:** WriteGear utilizes [**FFmpeg**](https://ffmpeg.org/)(_a powerful tool that can do almost anything you can imagine with multimedia files_) powerful encoders to encode and reduce the output to a smaller size, without sacrificing the video quality in this mode. This class provides us silent and flexible control to use all the parameters available within FFmpeg to manipulate the properties (`quality, codecs, format, and size, etc.`) of output video easily and it robustly handles errors/warnings all along. **Check out this Mode's more detailed Usage [here](https://github.com/abhiTronix/vidgear/wiki/Compression-Mode:-FFmpeg).**

2. **In Non-Compression Mode:** WriteGear utilizes basic OpenCV's inbuilt [**VideoWriter class**](https://docs.opencv.org/3.4/d8/dfe/classcv_1_1VideoCapture.html) in this mode. It also similarly supports parameters/properties manipulation of OpenCV VideoWriter, but this mode lacks the ability to manipulate video compression while encoding. **Check out this Mode's more detailed Usage [here](https://github.com/abhiTronix/vidgear/wiki/Non-Compression-Mode:-OpenCV).**

---

  ### Warning: :warning: 
* **``` In case WriteGear class fails to detect valid FFmpeg executables on your system(even if Compression Mode is enabled), it can automatically fallbacks to Non-Compression Mode.```**

* **Follow this [WIKI Page](https://github.com/abhiTronix/vidgear/wiki/FFmpeg-Installation) for FFmpeg installation.**
---

&nbsp; 

## Importing:

You can import this class as follows:
```python
from vidgear.gears import WriteGear
```

&nbsp; 

## Important WriteGear Functions: :chains: 
1. **`write(self, frame, rgb_mode = False)`** : pipelines ndarray frames to valid Video File. 
   #### Parameters:
   * *`rgb_mode`*:  set this flag to enable **RGB Mode** - ***specifies that incoming frames are of RGB format(instead of default BGR)***. Its default value is `False`. This flag only works in Compression Mode.

2. **`reset(self)`**: This function simply **Resets** the Initialization Process - meaning that if you want to write a new video with the same name but with different frames, frame-size and frame-channels than previous, then you can call this function at any instant inside the loop. Check out its usage example [here](https://github.com/abhiTronix/vidgear/wiki/Compression-Mode:-FFmpeg#3-writegear-classcompression-mode-with-reset-function).

   ----
   :warning: **Precaution:** ***WriteGear will reinitialize itself with new values and will overwrite the previous file when this function is called!***

   ----

3. **`close(self)`**: It safely Terminates the Write process. Therefore it is compulsory to call this function at the end of the main function. 

   ----
   :warning: **Precaution:** ***Heavy files takes time to render, therefore it sometimes delays(~1-2secs), Kindly wait till the function exit itself and DO NOT kill the process instead.***

   ----

&nbsp; 

## Usage: :hammer: 
### 1. WriteGear Class(Compression Mode: FFmpeg):
[**See here for details and complete example**](https://github.com/abhiTronix/vidgear/wiki/Compression-Mode:-FFmpeg#basic-usagecompression-mode-only-hammer)

### 2. WriteGear Class(Non-Compression Mode: OpenCV):
[**See here for details and complete example**](https://github.com/abhiTronix/vidgear/wiki/Non-Compression-Mode:-OpenCV#basic-usagenon-compression-mode-only-hammer)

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

4. **`**output_params`**(dict): sets all properties supported by FFmpeg(in Compression Mode)/ OpenCV's VideoWriter(in Non-Compression Mode) properties to the input video stream in CamGear Class. All the valid User-defined FFmpeg/OpenCV's VideoWriter output video file parameters/properties manipulation is currently supported. This attribute provides the flexibility to manipulate output video directly. In addition, other [special attributes](https://github.com/abhiTronix/vidgear/wiki/Compression-Mode:-FFmpeg#2-supported-encoders-and-parameters) to manipulate WriteGear inbuilt properties are also supported. 

   :eye_speech_bubble:  **All supported parameters details and their usage is depicted in the following links:**

   * [For Compression Mode](https://github.com/abhiTronix/vidgear/wiki/Compression-Mode:-FFmpeg#output-parameterscompression-mode-only)
   * [For Non-Compression Mode](https://github.com/abhiTronix/vidgear/wiki/Non-Compression-Mode:-OpenCV#2-supported-fourcc-and-parameters)

5. **`logging`**(boolean): set this flag to `enable/disable` error logging essential for debugging. Its default value is `False`.




