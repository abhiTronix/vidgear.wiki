<h1 align="center">
  <img src="https://abhitronix.github.io/img/vidgear/vidgear logo.svg" alt="VidGear Logo" width="50%"/>
</h1>

# Supported CamGear Source Attribute Values

The CamGear API's [`**option`](https://github.com/abhiTronix/vidgear/wiki/CamGear#parameters-and-attributes-wrench) dictionary parameter that helps us to pass user-defined attributes supported by [OpenCV's VideoCapture API](https://docs.opencv.org/master/d8/dfe/classcv_1_1VideoCapture.html#a57c0e81e83e60f36c83027dc2a188e80) to the input source stream. This attribute provides us the flexibility to manipulate Source properties directly without any hassle. 

&nbsp; 

&nbsp; 

### Table of Contents:

* [**Important Information**](#important-information-warning)
* [**Supported Attributes**](#supported-attributes)
* [**Usage Example**](#usage-example)

&nbsp; 

&nbsp; 

---
### Important Information: :warning: 

* _Remember, Not all parameters are supported by all cameras which is one of the most troublesome parts of the OpenCV library. Each camera type, from android cameras to USB cameras to professional ones offer a different interface to modify its parameters. Therefore there are many branches in OpenCV code to support as many of them, but of course, not all possible devices are covered and thereby works._ 

* _To check parameter values supported by your webcam, you can hook your camera to your Linux machine and use the command `v4l2-ctl -d 0 --list-formats-ext` (where 0 is an index of the given camera) to list the supported video parameters and their values or otherwise refer its datasheet(if available)._

* _Also, Special parameter such as [`THREADED_QUEUE_MODE`](https://github.com/abhiTronix/vidgear/wiki/Threaded-Queue-Mode#manually-disablingenabling-of-threaded-queue-mode) is also supported._

---


&nbsp; 

&nbsp; 

## Supported Attributes

**The supported dictionary Attributes values are as follows:**

|Values|Description|
|:--------------------------------------:	|:--------------------------------------------------------------------------------------------------------------------	|
| CAP_PROP_POS_MSEC 	| Current position of the video file in milliseconds. 	|
| CAP_PROP_POS_FRAMES 	| 0-based index of the frame to be decoded/captured next. 	|
| CAP_PROP_POS_AVI_RATIO 	| Relative position of the video file: 0=start of the film, 1=end of the film. 	|
| CAP_PROP_FRAME_WIDTH 	| Width of the frames in the video stream. 	|
| CAP_PROP_FRAME_HEIGHT 	| Height of the frames in the video stream. 	|
| CAP_PROP_FPS 	| Frame rate. 	|
| CAP_PROP_FOURCC 	| 4-character code of codec. see [VideoWriter::fourcc](https://docs.opencv.org/master/dd/d9e/classcv_1_1VideoWriter.html#afec93f94dc6c0b3e28f4dd153bc5a7f0). 	|
| CAP_PROP_FRAME_COUNT 	| Number of frames in the video file. 	|
| CAP_PROP_FORMAT 	| Format of the Mat objects returned by [VideoCapture::retrieve()](https://docs.opencv.org/master/d8/dfe/classcv_1_1VideoCapture.html#a9ac7f4b1cdfe624663478568486e6712). 	|
| CAP_PROP_MODE 	| Backend-specific value indicating the current capture mode. 	|
| CAP_PROP_BRIGHTNESS 	| Brightness of the image (only for those cameras that support). 	|
| CAP_PROP_CONTRAST 	| Contrast of the image (only for cameras). 	|
| CAP_PROP_SATURATION 	| Saturation of the image (only for cameras). 	|
| CAP_PROP_HUE 	| Hue of the image (only for cameras). 	|
| CAP_PROP_GAIN 	| Gain of the image (only for those cameras that support). 	|
| CAP_PROP_EXPOSURE 	| Exposure (only for those cameras that support). 	|
| CAP_PROP_CONVERT_RGB 	| Boolean flags indicating whether images should be converted to RGB. 	|
| CAP_PROP_WHITE_BALANCE_BLUE_U 	| Currently unsupported. 	|
| CAP_PROP_RECTIFICATION 	| Rectification flag for stereo cameras (note: only supported by DC1394 v 2.x backend currently). 	|
| CAP_PROP_MONOCHROME 	|  	|
| CAP_PROP_SHARPNESS 	|  	|
| CAP_PROP_AUTO_EXPOSURE 	| DC1394: exposure control done by camera, user can adjust reference level using this feature. 	|
| CAP_PROP_GAMMA 	|  	|
| CAP_PROP_TEMPERATURE 	|  	|
| CAP_PROP_TRIGGER 	|  	|
| CAP_PROP_TRIGGER_DELAY 	|  	|
| CAP_PROP_WHITE_BALANCE_RED_V 	|  	|
| CAP_PROP_ZOOM 	|  	|
| CAP_PROP_FOCUS 	|  	|
| CAP_PROP_GUID 	|  	|
| CAP_PROP_ISO_SPEED 	|  	|
| CAP_PROP_BACKLIGHT 	|  	|
| CAP_PROP_PAN 	|  	|
| CAP_PROP_TILT 	|  	|
| CAP_PROP_ROLL 	|  	|
| CAP_PROP_IRIS 	|  	|
| CAP_PROP_SETTINGS 	| Pop up video/camera filter dialog (note: only supported by DSHOW backend currently. The property value is ignored) 	|
| CAP_PROP_BUFFERSIZE 	|  	|
| CAP_PROP_AUTOFOCUS 	|  	|
| CAP_PROP_SAR_NUM 	| Sample aspect ratio: num/den (num) 	|
| CAP_PROP_SAR_DEN 	| Sample aspect ratio: num/den (den) 	|
| CAP_PROP_BACKEND 	| Current backend (enum VideoCaptureAPIs). Read-only property. 	|
| CAP_PROP_CHANNEL 	| Video input or Channel Number (only for those cameras that support) 	|
| CAP_PROP_AUTO_WB 	| enable/ disable auto white-balance 	|
| CAP_PROP_WB_TEMPERATURE 	| white-balance color temperature 	|

&nbsp; 

&nbsp; 

## Usage Example:

* [**CamGear API with Variable Properties**](https://github.com/abhiTronix/vidgear/wiki/CamGear#3-camgear-api-with-variable-properties)

&nbsp; 
