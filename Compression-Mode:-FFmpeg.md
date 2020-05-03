<h1 align="center">
  <img src="https://abhitronix.github.io/img/vidgear/vidgear logo.svg" alt="VidGear Logo" width="50%"/>
</h1>

# Compression Mode: Built upon FFmpeg

> _In WriteGear, When `compression_mode` parameter is enabled(.i.e [**`compression_mode = True`**](https://github.com/abhiTronix/vidgear/wiki/WriteGear#parameters-and-attributes-wrench)) and its default value is also `True`, WriteGear utilizes [**FFmpeg**](https://ffmpeg.org/) encoders to encode lossless multimedia files._

In Compression mode, WriteGear provide a complete, flexible & robust wrapper around [**FFmpeg**](https://ffmpeg.org/), a leading multimedia framework. It can process real-time video frames into a lossless compressed format with any suitable specification in just few easy lines of codes. These specifications include setting any video/audio property such as `bitrate, codec, framerate, resolution, subtitles,  etc.` easily as well complex tasks such as multiplexing video with audio in real-time(see this [example wiki ➶](https://github.com/abhiTronix/vidgear/wiki/Working-with-Audio)). 

Best of all, WriteGear grants the freedom to play with any FFmpeg parameter with its exclusive **Custom Commands function**(see this [example wiki ➶](https://github.com/abhiTronix/vidgear/wiki/Custom-FFmpeg-Commands-in-WriteGear-API#custom-ffmpeg-commands-in-writegear-api)), while handling all errors robustly. 

&nbsp; 

&nbsp; 

### Table of Contents:

* [**Important Information**](#important-information-warning)
* [**Output Parameters**](#output-parameters)
  * [Supported Parameters](#supported-parameters)
  * [Supported Encoders](#supported-encoders)
* [**Basic Usage**](#basic-usage)
  * [Bare-Minimum Example (Compression Mode)](#1-bare-minimum-example-compression-mode)
  * [WriteGear(Compression Mode) with RGB Mode](#2-writegearcompression-mode-with-rgb-mode)
  * [WriteGear(Compression Mode) control FrameRate](#3-writegearcompression-mode-control-framerate)
* [**Advanced Usage (Compression-Mode)**](#advanced-usage-compression-mode)
  * [Using hardware encoders with WriteGear API (Compression Mode)](#1-using-hardware-encoders-with-writegear-api-compression-mode)
  * [WriteGear API (Compression Mode) with other Gears](#2-writegear-api-compression-mode-with-other-gears)
  * [WriteGear API (Compression Mode) with OpenCV directly](#3-writegear-api-compression-mode-with-opencv-directly)

&nbsp; 

&nbsp;

----

### Important Information: :warning: 

* *WriteGear **MUST** requires FFmpeg executables for its Compression capabilities.* ***Follow this [WIKI Page ➶](https://github.com/abhiTronix/vidgear/wiki/FFmpeg-Installation) for its installation.***

* *In case WriteGear API fails to detect valid FFmpeg executables on your system(even if Compression Mode is enabled), **it will automatically fallback to [Non-Compression Mode](https://github.com/abhiTronix/vidgear/wiki/Non-Compression-Mode:-OpenCV).***

* ***DO NOT** feed frames to WriteGear with different dimensions or channels!, otherwise WriteGear will exit with `ValueError`.*

* *Heavy resolution multimedia files take time to render which can last up to _~.1-to-2 secs_, Kindly wait till the function terminates itself and **DO NOT** try to kill the process instead.*

----


&nbsp; 

&nbsp;


## Output Parameters:

> WriteGear allows us to exploit almost all FFmpeg supported parameters(_framerate, bitrate, codecs, format, and size, etc._) effortlessly and flexibly for encoding its output media files. 

To provide this functionality, WriteGear API provides `**output_param` parameter, in which the desired FFmpeg Parameters can be passed as dictionary attributes, which are explained below:

:warning: *Read [**FFmpeg Docs**](https://ffmpeg.org/documentation.html) carefully, before passing any values to `**output_param` dictionary parameter, Otherwise wrong values will result in undesired Errors and maybe no output.*

### Supported Parameters:

* **FFmpeg Parameters:** All parameters based on [encoder](#supported-encoders) in use are supported and can be passed as dictionary attributes in `output_param`. For example, to use *libx264 encoder* for producing a lossless output video, we can pass required parameters _(See [H.264 FFmpeg docs ➶](https://trac.ffmpeg.org/wiki/Encode/H.264) for more information on these parameters)_ as dictionary attributes as follows:

  ```python
   output_params = {"-vcodec":"libx264", "-crf": 0, "-preset": "fast", "-tune": "zerolatency"} 
  ```

  :bulb: _Kindly check [FFmpeg Docs ➶](https://ffmpeg.org/documentation.html) for such parameters._

* **Special WriteGear parameters:** In addition, WriteGear also supports some special parameters to manipulate its internal properties, these parameters are as follows:

  * **`-ffmpeg_download_path`** _(string)_: sets the custom directory for downloading FFmpeg Static Binaries(_in Windows Only_) during the [Auto-Installation](https://github.com/abhiTronix/vidgear/wiki/FFmpeg-Installation#a-auto-installation-recommended-approach) step. Otherwise, these binaries will auto-save to the default Temporary directory(for e.g. `C:/User/temp`). It can be used as follows: 

    ```python
    output_params = {"-ffmpeg_download_path": "C:/User/foo/foo1"}
    ```

  * **`-input_framerate`** _(float/int)_ : sets the constant framerate of the output. *See a working example [below ➶](https://github.com/abhiTronix/vidgear/wiki/Compression-Mode:-FFmpeg#3-writegearcompression-mode-control-framerate)*.
    
  * **`-output_dimensions`** _(tuple/list)_ : sets the dimensions(*size/resolution*) of the output video. Its value can either be a **tuple** => `(width,height)` or a **list** => `[width, height]` as follows: 
  
    ```python
    output_params = {"-output_dimensions": (1280,720)} #to produce a 1280x720 resolution/scale output video
    ```

### Supported Encoders: 

All the encoders that are compiled with FFmpeg in use, is supported by WriteGear API. You can check compiled encoders by running following command in your terminal:

  ```sh
  ffmpeg -encoders           # use `ffmpeg.exe -encoders` on windows
  ``` 


&nbsp;

&nbsp;

## Basic Usage

### 1. Bare-Minimum Example (Compression Mode):

```python
# import required libraries
from vidgear.gears import CamGear
from vidgear.gears import WriteGear
import cv2

# open any valid video stream(for e.g `myvideo.avi` file)
stream = CamGear(source='myvideo.avi').start() 

# Define writer with default parameters and suitable output filename for e.g. `Output.mp4`
writer = WriteGear(output_filename = 'Output.mp4') 

# loop over
while True:

    # read frames from stream
    frame = stream.read()

    # check for frame if Nonetype
    if frame is None:
        break


    # {do something with the frame here}


    # write frame to writer
    writer.write(frame)

    # Show output window
    cv2.imshow("Output Frame", frame)

    # check for 'q' key if pressed
    key = cv2.waitKey(1) & 0xFF
    if key == ord("q"):
        break

# close output window
cv2.destroyAllWindows()

# safely close video stream
stream.stop()

# safely close writer
writer.close()
```

&nbsp; 

### 2. WriteGear(Compression Mode) with RGB Mode:

In WriteGear, the `write()` method contains `rgb_mode` boolean parameter, which if enabled _(i.e. `rgb_mode=True`)_, specifies that incoming frames are of RGB format _(instead of default BGR format)_, thereby known as **RGB Mode**. Here's an example:

```python
# import required libraries
from vidgear.gears import VideoGear
from vidgear.gears import WriteGear
import cv2

# Open live video stream on webcam at first index(i.e. 0) device
stream = VideoGear(source=0).start()

# Define writer with default parameters and suitable output filename for e.g. `Output.mp4`
writer = WriteGear(output_filename = 'Output.mp4') 

# loop over
while True:

    # read frames from stream
    frame = stream.read()

    # check for frame if Nonetype
    if frame is None:
        break


    # simulating RGB frame for example
    frame_rgb = frame[:,:,::-1]


    # writing RGB frame to writer
    writer.write(frame_rgb, rgb_mode = True) #activate RGB Mode

    # Show output window
    cv2.imshow("Output Frame", frame)

    # check for 'q' key if pressed
    key = cv2.waitKey(1) & 0xFF
    if key == ord("q"):
        break

# close output window
cv2.destroyAllWindows()

# safely close video stream
stream.stop()

# safely close writer
writer.close()
```

&nbsp; 

### 3. WriteGear(Compression Mode) control FrameRate: 

> The WriteGear contains [`-input_framerate`](https://github.com/abhiTronix/vidgear/wiki/Compression-Mode:-FFmpeg#2-supported-encoders-and-parameters)  parameter, which allow us to control/set the constant framerate of output video. Here's an example:

In this code, we will retrieve framerate from CamGear API stream and set it as `-input_framerate` parameter on WriteGear:

```python
# import required libraries
from vidgear.gears import CamGear
from vidgear.gears import WriteGear
import cv2

# Open live video stream on webcam at first index(i.e. 0) device
stream = CamGear(source=0).start()

# retrieve framerate from CamGear Stream and pass it as `-input_framerate` parameter
output_params = {"-input_framerate":stream.framerate}

# Define writer with defined parameters and suitable output filename for e.g. `Output.mp4`
writer = WriteGear(output_filename = 'Output.mp4', **output_params)

# loop over
while True:

    # read frames from stream
    frame = stream.read()

    # check for frame if Nonetype
    if frame is None:
        break


    # {do something with the frame here}


    # write frame to writer
    writer.write(frame)

    # Show output window
    cv2.imshow("Output Frame", frame)

    # check for 'q' key if pressed
    key = cv2.waitKey(1) & 0xFF
    if key == ord("q"):
        break

# close output window
cv2.destroyAllWindows()

# safely close video stream
stream.stop()

# safely close writer
writer.close()
```

&nbsp; 

&nbsp;

## Advanced Usage (Compression-Mode):

&nbsp; 

---
### Important Note: :warning: 

* *In Compression Mode, you can speed up the execution time by disabling logging (.i.e `logging = False`) and by tweaking output FFmpeg parameters (i.e. `output_params`), for e.g Use `'-preset: ultrafast'` in case of 'libx264' encoder. **Look into [FFmpeg docs ➶](https://ffmpeg.org/documentation.html) for such HACKS!***

* *Always use `writer.close()` at the very end of the main code. **NEVER USE IT INBETWEEN CODE** to avoid undesired behavior.*
---

&nbsp;

### 1. Using hardware encoders with WriteGear API (Compression Mode):


> By default, WriteGear API uses *libx264 encoder* for encoding its output files. But you can change encoder to your suitable [supported encoder](#supported-encoders) by passing `-vcodec` FFmpeg parameter as attribute in its [*output_param*](https://github.com/abhiTronix/vidgear/wiki/WriteGear#parameters-and-attributes-wrench) dictionary. In addition to this, you can also specify the additional properties/features of your system's GPU easily. 

&nbsp;

:warning: _This example is just conveying the idea on how to use FFmpeg's hardware encoders with WriteGear API in Compression mode, which **MAY/MAY NOT** suits your system. Kindly use suitable parameters based your supported system and FFmpeg configurations only._

&nbsp;

In this example, we will be using `h264_vaapi` as our hardware encoder and also optionally be specifying our device hardware's location (i.e. `'-vaapi_device':'/dev/dri/renderD128'`) and other features such as `'-vf':'format=nv12,hwupload'`. But first to use `h264_vaapi` encoder, remember to check if its available and compiled with VAAPI support by executing following one-liner command in your terminal:

```sh
ffmpeg  -hide_banner -encoders | grep vaapi 

 V..... h264_vaapi           H.264/AVC (VAAPI) (codec h264)
 V..... hevc_vaapi           H.265/HEVC (VAAPI) (codec hevc)
 V..... mjpeg_vaapi          MJPEG (VAAPI) (codec mjpeg)
 V..... mpeg2_vaapi          MPEG-2 (VAAPI) (codec mpeg2video)
 V..... vp8_vaapi            VP8 (VAAPI) (codec vp8)
```

#### Example Code:

```python
# import required libraries
from vidgear.gears import CamGear
from vidgear.gears import WriteGear
import cv2

# Open live webcam video stream on first index(i.e. 0) device
stream = CamGear(source=0, logging=True).start() 

# define required FFmpeg parameters for your writer
output_params = {'-vcodec': 'h264_vaapi', '-vaapi_device':'/dev/dri/renderD128', '-vf':'format=nv12,hwupload'} 

# Define writer with defined parameters and suitable output filename for e.g. `Output.mp4`
writer = WriteGear(output_filename = 'Output.mp4', **output_params)

# loop over
while True:

    # read frames from stream
    frame = stream.read()

    # check for frame if Nonetype
    if frame is None:
        break


    # {do something with the frame here}


    # write frame to writer
    writer.write(frame)

    # Show output window
    cv2.imshow("Output Frame", frame)

    # check for 'q' key if pressed
    key = cv2.waitKey(1) & 0xFF
    if key == ord("q"):
        break

# close output window
cv2.destroyAllWindows()

# safely close video stream
stream.stop()

# safely close writer
writer.close()
```

&nbsp; 


### 2. WriteGear API (Compression Mode) with other Gears: 

> WriteGear can be used in conjunction with any other Gear effortlessly. 

The suitable example with `compression_mode = True` is as follows:

```python
# import required libraries
from vidgear.gears import VideoGear
from vidgear.gears import WriteGear
import cv2


# define suitable tweak parameters for your stream.
options = {"CAP_PROP_FRAME_WIDTH ":320, "CAP_PROP_FRAME_HEIGHT":240, "CAP_PROP_FPS ":60}

# define suitable (Codec,CRF,preset) FFmpeg parameters for writer
output_params = {"-vcodec":"libx264", "-crf": 0, "-preset": "fast"}

# open live video stream on webcam at first index(i.e. 0) device and apply source tweak parameters
stream = VideoGear(source=0, logging=True, **options).start()

# Define writer with defined parameters and suitable output filename for e.g. `Output.mp4`
writer = WriteGear(output_filename = 'Output.mp4', logging = True, **output_params)


# loop over
while True:

    # read frames from stream
    frame = stream.read()

    # check for frame if Nonetype
    if frame is None:
        break


    # {do something with the frame here}
    # lets convert frame to gray for this example
    gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)

    # write gray frame to writer
    writer.write(gray)

    # Show output window
    cv2.imshow("Output Gray Frame", gray)

    # check for 'q' key if pressed
    key = cv2.waitKey(1) & 0xFF
    if key == ord("q"):
        break

# close output window
cv2.destroyAllWindows()

# safely close video stream
stream.stop()

# safely close writer
writer.close()
```
&nbsp; 

### 3. WriteGear API (Compression Mode) with OpenCV directly: 

> You can easily use WriterGear directly with any Video Processing library(_For e.g OpenCV itself_). 

The suitable example with `compression_mode = True` is as follows:

```python
# import required libraries
from vidgear.gears import WriteGear
import cv2

# define suitable (Codec,CRF,preset) FFmpeg parameters for writer
output_params = {"-vcodec":"libx264", "-crf": 0, "-preset": "fast"}

# Open suitable video stream, such as webcam on first index(i.e. 0)
stream = cv2.VideoCapture(0) 

# Define writer with defined parameters and suitable output filename for e.g. `Output.mp4`
writer = WriteGear(output_filename = 'Output.mp4', logging = True, **output_params)

# loop over
while True:

    # read frames from stream
    (grabbed, frame) = stream.read()

    # check for frame if not grabbed
    if not grabbed:
      break

    # {do something with the frame here}
    # lets convert frame to gray for this example
    gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)

    # write gray frame to writer
    writer.write(gray)

    # Show output window
    cv2.imshow("Output Gray Frame", gray)

    # check for 'q' key if pressed
    key = cv2.waitKey(1) & 0xFF
    if key == ord("q"):
        break

# close output window
cv2.destroyAllWindows()

# safely close video stream
stream.stop()

# safely close writer
writer.close()
```

&nbsp; 
