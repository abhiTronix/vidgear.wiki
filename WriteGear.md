<h1 align="center">
  <img src="https://abhitronix.github.io/img/vidgear/vidgear logo.svg" alt="VidGear Logo" width="50%"/>
</h1>

# WriteGear API

> WriteGear handles various powerful Writer Tools that provide us the freedom to do almost anything imagine with multimedia files.

WriteGear API provide a complete, flexible & robust wrapper around [**FFmpeg**](https://ffmpeg.org/), a leading multimedia framework. With WriteGear, we can process real-time video frames into a lossless compressed format with any suitable specification in just few easy lines of codes. These specifications include setting any video/audio property such as `bitrate, codec, framerate, resolution, subtitles,  etc.` easily as well complex tasks such as multiplexing video with audio in real-time(see this [example wiki](https://github.com/abhiTronix/vidgear/wiki/Working-with-Audio#a-live-audio-input-to-writegear-class)). Best of all, WriteGear grants the freedom to play with any FFmpeg parameter with its exclusive custom Command function(see this [example wiki](https://github.com/abhiTronix/vidgear/wiki/Custom-FFmpeg-Commands-in-WriteGear-API#custom-ffmpeg-commands-in-writegear-api)), while handling all errors robustly. 

In addition to this, WriteGear also provides flexible access to [**OpenCV's VideoWriter API**](https://docs.opencv.org/3.4/d8/dfe/classcv_1_1VideoCapture.html) which provides some basic tools for video frames encoding but without compression.

&nbsp;  

&nbsp; 

### Table of Contents:

* [**Modes of Operation**](#modes-of-operation)
* [**Important Information**](#important-information-warning)
* [**Importing**](#importing)
* [**Usage**](#usage-hammer)
  * [WriteGear API(Compression Mode: FFmpeg):](#1-writegear-apicompression-mode-ffmpeg)
  * [WriteGear API(Non-Compression Mode: OpenCV](#2-writegear-apinon-compression-mode-opencv)
  * [Bonus: Custom FFmpeg Commands in WriteGear API](#bonus-custom-ffmpeg-commands-in-writegear-api)
* [**Parameters and Attributes**](#parameters-and-attributes-wrench)

&nbsp; 

&nbsp;

## Modes of Operation:

**WriteGear primarily operates in the following two modes:**

  * **Compression Mode:** In this mode, WriteGear utilizes [**FFmpeg**](https://ffmpeg.org/) inbuilt encoders to encode lossless multimedia files. It provides us the ability to exploit almost any available parameters available within FFmpeg, with so much ease and flexibility and while doing that it robustly handles all errors/warnings quietly. **You can find more about this mode [here ➶](https://github.com/abhiTronix/vidgear/wiki/Compression-Mode:-FFmpeg)**.

  * **Non-Compression Mode:** In this mode, WriteGear utilizes basic [**OpenCV's inbuilt VideoWriter API**](https://docs.opencv.org/3.4/d8/dfe/classcv_1_1VideoCapture.html). Similar to compression mode, WriteGear also supports all parameters manipulation available within this API. But this mode lacks the ability to manipulate encoding parameters and other important features like video compression, audio encoding, etc. **You can learn about this mode [here ➶](https://github.com/abhiTronix/vidgear/wiki/Non-Compression-Mode:-OpenCV)**.


&nbsp; 

&nbsp; 

----

### Important Information: :warning: 

* ***DO NOT** feed frames to WriteGear with different dimensions or channels!, otherwise WriteGear will exit with `ValueError`.*

* *It is advised to enable logging (`logging = True`) on the first run, to easily identify any runtime errors.*

* *In case WriteGear API fails to detect valid FFmpeg executables on your system(even if Compression Mode is enabled), **it will automatically fallback to Non-Compression Mode.** :bulb: Follow this [WIKI Page ➶](FFmpeg-Installation) for FFmpeg installation.*

* *Heavy resolution multimedia files take time to render which can last up to _~.1-to-2 secs_, Kindly wait till the function terminates itself and **DO NOT** try to kill the process instead.*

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

## Usage: :hammer: 

### 1. WriteGear API(Compression Mode: FFmpeg):
[**See here for details and complete example ➶**](https://github.com/abhiTronix/vidgear/wiki/Compression-Mode:-FFmpeg#compression-mode-built-upon-ffmpeg)

### 2. WriteGear API(Non-Compression Mode: OpenCV):
[**See here for details and complete example ➶**](https://github.com/abhiTronix/vidgear/wiki/Non-Compression-Mode:-OpenCV#non-compression-mode-built-upon-opencv-videowriter-class)

### Bonus: Custom FFmpeg Commands in WriteGear API
[**See here for details and complete example ➶**](https://github.com/abhiTronix/vidgear/wiki/Custom-FFmpeg-Commands-in-WriteGear-API#custom-ffmpeg-commands-in-writegear-api)

&nbsp; 

&nbsp; 


## Parameters and Attributes: :wrench: 

* **`output_filename`** (_string_) : sets the valid output Video filename/path for the output video. Its valid inputs are:
  
  * **Path to directory**: Valid path of the directory to save the output video file. In this case, the `WriteGear` API will automatically assign a unique filename (_with a default extension i.e.`.mp4`_) as follows:

    ```python
    writer = WriteGear(output_filename = '/home/foo/foo1') #Define writer 
    ```
  
  * **Filename** (*with/without path*): Valid filename(_with valid extension_) of the output video file. 

    ```python
    writer = WriteGear(output_filename = 'output.mp4') #Define writer 
    ```

    **Note: :bulb:** _Make sure to provide valid filename with valid file-extension based on the encoder(in case of FFmpeg) & FOURCC(in case of OpenCV) whichever being used based on selected compression mode._


* **`compression_mode`** (_boolean_) : selects the WriteGear's [Mode of Operation](#modes-of-operation). If this parameter is enabled _(.i.e `compression_mode = True`)_ WriteGear utilized the **FFmpeg Pipeline** to encode output video, and if it's disabled _(.i.e `compression_mode = False`)_, the **OpenCV's VideoWriter API** will be used for encoding. Its default value is `True`.

* **`custom_ffmpeg`** (_string_) : In Compression Mode, this parameter assigns the custom _path/directory_ where the custom FFmpeg executables are located.

  :bulb: _On Windows Machine, if custom FFmpeg executables path/directory is not provided through `custom_ffmpeg` parameter in Compression Mode, then WriteGear will [automatically download and extract suitable Static FFmpeg binaries to Temporary directory](https://github.com/abhiTronix/vidgear/wiki/FFmpeg-Installation#a-auto-installation-recommended-approach)._


* **`**output_params`** (_dict_) : provides the complete flexibility to pass all the supported parameters to [**FFmpeg** _(in Compression Mode)_](https://github.com/abhiTronix/vidgear/wiki/Compression-Mode:-FFmpeg#output-parameterscompression-mode-only) or [**OpenCV's VideoWriter** _(in Non-Compression Mode)_](https://github.com/abhiTronix/vidgear/wiki/Non-Compression-Mode:-OpenCV#2-supported-encoders-and-parameters), whichever being accessed by the user. In addition to these parameters, other [special parameters](https://github.com/abhiTronix/vidgear/wiki/Compression-Mode:-FFmpeg#2-supported-encoders-and-parameters) to manipulate WriteGear's internal properties, are also supported. 

   **All supported parameters details and their usage is depicted in the following links:**
   * [**For Compression Mode ➶**](https://github.com/abhiTronix/vidgear/wiki/Compression-Mode:-FFmpeg#output-parameterscompression-mode-only)
   * [**For Non-Compression Mode ➶**](https://github.com/abhiTronix/vidgear/wiki/Non-Compression-Mode:-OpenCV#output-parametersnon-compression-mode-only)

* **`logging`** (_boolean_) : set this flag to `enable/disable` logging, essential for debugging. Its default value is `False`.

&nbsp; 