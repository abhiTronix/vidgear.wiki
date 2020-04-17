<h1 align="center">
  <img src="https://abhitronix.github.io/img/vidgear/vidgear logo.svg" alt="VidGear Logo" width="50%"/>
</h1>

# WriteGear API 

WriteGear is undoubtedly the most powerful Video Processing Gear of them all. It solely handles various powerful FFmpeg tools that allow us to do almost anything you can imagine with multimedia files. _With WriteGear API, you can process real-time video frames into a lossless format and specification suitable for our playback in just a few lines of codes. These specifications include setting bitrate, codec, framerate, resolution, subtitles, compression, etc._ Furthermore, we can multiplex extracted audio at the output with compression and all that in real-time **_(see [this example](https://github.com/abhiTronix/vidgear/wiki/Working-with-Audio#a-live-audio-input-to-writegear-class))_**. In addition to this, WriteGear also provides flexible access to OpenCV's VideoWriter API which provide some basic tools for video frames encoding but without compression.

&nbsp; 

## Modes:

**WriteGear primarily operates in the following two modes:**

  * **Compression Mode:** In this mode, WriteGear utilizes [**`FFmpeg's`**](https://ffmpeg.org/) inbuilt encoders to encode lossless multimedia files. It provides us the ability to exploit almost any available parameters available within FFmpeg, with so much ease and flexibility and while doing that it robustly handles all errors/warnings quietly. **You can find more about this mode [here](https://github.com/abhiTronix/vidgear/wiki/Compression-Mode:-FFmpeg)**.

  * **Non-Compression Mode:** In this mode, WriteGear utilizes basic OpenCV's inbuilt [**VideoWriter API**](https://docs.opencv.org/3.4/d8/dfe/classcv_1_1VideoCapture.html). Similar to compression mode, WriteGear also supports all parameters manipulation available within OpenCV's VideoWriter API. But this mode lacks the ability to manipulate encoding parameters and other important features like video compression, audio encoding, etc. **You can learn about this mode [here](https://github.com/abhiTronix/vidgear/wiki/Non-Compression-Mode:-OpenCV)**.


&nbsp; 

----

### Warning: :warning: 
* **DO NOT feed frames to WriteGear with different dimensions or channels!, otherwise WriteGear will exit with `ValueError`.**

* **In case WriteGear API fails to detect valid FFmpeg executables** on your system(_even if Compression Mode is enabled_), **it will automatically fallbacks to Non-Compression Mode.** *Follow this [WIKI Page](FFmpeg-Installation) for FFmpeg installation.*

----

&nbsp; 

&nbsp; 


## Importing:

You can import WriteGear as follows:
```python
from vidgear.gears import WriteGear
```

&nbsp; 

&nbsp; 


## Functions: :chains: 
1. **`write(frame, rgb_mode = False)`** : pipelines ndarray frames to valid Video File. 
   #### Parameters:
   * *`rgb_mode`*:  set this flag to enable **RGB Mode** - ***specifies that incoming frames are of RGB format(instead of default BGR)*** in Compression Mode. Its default value is `False`. See its usage example [here](https://github.com/abhiTronix/vidgear/wiki/Compression-Mode:-FFmpeg#2-writegearcompression-mode-with-rgb-mode).

2. **`close()`**: It safely Terminates the Write process. Therefore it is compulsory to call this function at the end of the main function. 

&nbsp; 

---

:warning: **Warning:** *Heavy resolution multimedia files take time to render which can last up to _~.1-to-3 secs_, Kindly wait till the function exit itself and **DO NOT** try to kill the process instead.*

---

&nbsp; 


&nbsp; 

## Usage: :hammer: 
### 1. WriteGear API(Compression Mode: FFmpeg):
[**See here for details and complete example**](https://github.com/abhiTronix/vidgear/wiki/Compression-Mode:-FFmpeg#compression-mode-built-upon-ffmpeg)

### 2. WriteGear API(Non-Compression Mode: OpenCV):
[**See here for details and complete example**](https://github.com/abhiTronix/vidgear/wiki/Non-Compression-Mode:-OpenCV#non-compression-mode-built-upon-opencv-videowriter-class)

### Bonus: Custom FFmpeg Commands in WriteGear API
[**See here for details and complete example**](https://github.com/abhiTronix/vidgear/wiki/Custom-FFmpeg-Commands-in-WriteGear-API#custom-ffmpeg-commands-in-writegear-api)

&nbsp; 

&nbsp; 


## Parameters and Attributes: :wrench: 

**1. output_filename**(_string_): sets the valid output Video filename/path. Its Valid Inputs are:
  * **path**: Valid path of the directory to save the output video file. In this case, the `WriteGear` API will automatically assign a unique filename (_with a default extension i.e.`.mp4`_).  
  * **filename**(*with/without path*): Valid filename(_with valid extension_) of the output video file. 

    :stop_button: **Note: _Make sure to provide valid _filename_ with valid _file-extension_ based on the encoder(_in case of FFmpeg_) & FOURCC(_in case of OpenCV_) whichever being used based on selected compression mode._**


**2. compression_mode**(_boolean_): if enabled(`compression=True`) WriteGear API will utilize the FFmpeg executables to encode output video and if disabled(`compression=False`) the OpenCV's VideoWriter API will be used. Its default value is `True`.

**3. custom_ffmpeg**(_string_): In Compression Mode, if specified, it assigns the custom path/directory where the custom FFmpeg executables are located.

:warning: ***Note: For Compression Mode, it is compulsory to provide custom binaries on a Windows OS Machine, otherwise WriteGear API will [automatically download and extract suitable Static FFmpeg binaries to Temporary directory](https://github.com/abhiTronix/vidgear/wiki/FFmpeg-Installation#a-auto-installation-recommended-approach).***


**4. `**output_params`**(_dict_): This parameter provides the flexibility to manipulate almost all parameters/properties which are supported by [FFmpeg(in Compression Mode)](https://github.com/abhiTronix/vidgear/wiki/Compression-Mode:-FFmpeg#output-parameterscompression-mode-only) or [OpenCV's VideoWriter(in Non-Compression Mode)](https://github.com/abhiTronix/vidgear/wiki/Non-Compression-Mode:-OpenCV#2-supported-encoders-and-parameters) whichever being accessed. In addition to these parameters, other [special parameters](https://github.com/abhiTronix/vidgear/wiki/Compression-Mode:-FFmpeg#2-supported-encoders-and-parameters) to manipulate WriteGear API's internal properties are also supported. 

   :eye_speech_bubble:  **All supported parameters details and their usage is depicted in the following links:**

   * [**For Compression Mode**](https://github.com/abhiTronix/vidgear/wiki/Compression-Mode:-FFmpeg#output-parameterscompression-mode-only)
   * [**For Non-Compression Mode**](https://github.com/abhiTronix/vidgear/wiki/Non-Compression-Mode:-OpenCV#output-parametersnon-compression-mode-only)


**5. logging**(_boolean_): set this flag to `enable/disable` error logging essential for debugging. Its default value is `False`.




