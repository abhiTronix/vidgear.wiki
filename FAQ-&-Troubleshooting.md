<h1 align="center">
  <img src="https://abhitronix.github.io/img/vidgear/vidgear logo.svg" alt="VidGear Logo" width="50%"/>
</h1>

<h1 align="center">
  <img src="https://abhitronix.github.io/img/vidgear/vidgear logo.svg" alt="VidGear Logo" width="50%"/>
</h1>

# Frequently Asked Questions:


### General Questions:

- [Gears, What are these?](#1)
- [How to install VidGear Python Library?](#2)
- ["I'm new to python programming", How to use vidgear in my projects?](#3)
- ["VidGear is ultrafast". But How?](#4)
- [Why VidGear APIs not working for me?](#5)
- [How do I report an issue?](#6)
- [Can I ask my question directly without raising an issue?](#7)
- [How to contribute to VidGear development?](#8)
- [What OSes are supported by VidGear?](#9)
- [What Python versions are supported by VidGear?](#10)
- [Can I include VidGear in my project commercially or not?](#11)
- ["I Love using VidGear", How can I support it?](#12)


### CamGear API Questions:

- [What is CamGear API and what does it do?](#13)
- [How to get started with CamGear API?](#14)
- [Why CamGear is throwing `RuntimeError`?](#15)
- [How to change OpenCV source backend in CamGear API?](#16)
- [How to get framerate of the source?](#17)
- [How to open `http(s), rtp, rstp, rtmp, mms` like network streams?](#18)
- [How to open Gstreamer pipeline in vidgear?](#19)
- [How to set webcam resolution?](#20)
- [How to play YouTube Live Stream and Video in CamGear API?](#21)
- [Can I play 4k video with vidgear?](#22)
- [How to use Color Manipulation feature?](#23)
- [How to synchronize between two cameras?](#24)
- [Can I use GPU to decode the video?](#25)

### WriteGear API Questions:

- [What is WriteGear API and what does it do?](#26)
- [How to get started with WriteGear API?](#27)
- [Why there are two modes in WriteGear and how to enable them?](#28)
- [Why WriteGear is throwing `ValueError`?](#29)
- [Why WriteGear is switching to Non-compression Mode, even if it is not enable?](#30)
- [How to install and configure FFmpeg correctly on my machine?](#31)
- [How to use WriteGear with OpenCV directly?](#32)
- [What FFmpeg encoders, features and parameters are supported by WriteGear in compression mode?](#33)
- [What OpenCV FOURCC, features and parameters are supported by WriteGear in non-compression mode?](#34)
- [Why this FOURCC is not working in non-compression mode?](#35)
- [Are RGB frames are supported by WriteGear?](#36)
- [How to control output video framerate in compression mode?](#37)
- [Can I pass my custom FFmpeg commands directly in WriteGear API?](#38)
- [How to use specific hardware encoder in WriteGear?](#39)
- [How to add live audio to WriteGear?](#40)
- [How to separate and merge audio from/to video?](#41)
- [Why my FFmpeg command is not working?](#42)
- [Can I write frames to the network with WriteGear?](#43)

### NetGear API Questions:

- [What is NetGear API and what does it do?](#44)
- [How to get started with NetGear API?](#45)
- [What messaging patterns and protocols are supported by NetGear API?](#46)
- [What are different modes of operations in NetGear API?](#47)
- [How to receive frames from multiple Servers at the same time through NetGear API?](#48)
- [How to send data along with frames in Multi-Server Mode?](#49)
- [How to use enable Encryption and Authentication in NetGear API?](#50)
- [How to send custom data along with frames bi-directionally in NetGear API?](#51)
- [What kind of data can be sent bi-directionally in bi-directional mode?](#52)
- [How to send frames faster using frame compression in NetGear API?](#53)
- [Which compression format is the fastest for NetGear API?](#54)
- [How to use NetGear API with OpenCV frames directly?](#55)
- [Why NetGear API not working correctly?](#56)
- [Why NetGear is slow?](#57)

### VideoGear API & Stabilizer Class Questions:

- [How to use real-time Video Stabilization?](#58)
- [How much latency in Stabilization you would typically expect for a live video feed?](#59)
- [How to remove black borders in output video after stabilizing it?](#60)
- [How to save Stabilized video?](#61)
- [How to use Stabilizer directly with OpenCV?](#62)
- [Why stabilization is not working for my video?](#63)

### PiGear API Questions:

- [What is PiGear API and what does it do?](#64)
- [How to get started with PiGear API?](#65)
- [Why my camera module is not detected by PiGear](#66)
- [Why PiGear is throwing `SystemError`?](#67)
- [How to change Camera Module settings in PiGear?](#68)
- ["Video output is too dark with PiGear", Why?](#69)
- [How to select camera index with PiGear in Pi Compute modules with two RPi cameras?](#70)

### ScreenGear API Questions:

- [What is ScreenGear API and what does it do?](#71)
- [How to get started with ScreenGear API?](#72)
- [How to define area on screen with ScreenGear?](#73)
- [How to record video from all connected screens?](#74)
- [How to save recorded video?](#75)


### WebGear API Questions:

- [What is WebGear API and what does it do?](#76)
- [How to get started with WebGear API?](#77)
- ["WebGear is throwing `ModuleNotFoundError` on importing", Why?](#78)
- [Can WebGear work without Internet?](#79)
- [Can I run WebGear from terminal?](#80)
- [How can I add/mount my custom folder to WebGear Routing Tables?](#81)
- [How can I add my custom WebPage to WebGear Routing Tables?](#82)
- [Can I delete/rename the WebGear default data?](#83)
- [Can I manipulate frames before sending it to Webgear Server?](#84)
- [How to send OpenCV frames directly to Webgear Server?](#85)
- [How to use WebGear with other Gears?](#86)
- [Can I re-download default data in WebGear?](#87)
- [Can I change default data folder?](#88)
- ["WebGear is too slow on my browser", How can I make it run faster?](#89)
- [What Browsers are supported WebGear API?](#90)


### NetGear_Async API Questions:

- [What is NetGear_Async API and what does it do?](#91)
- [How to get started with NetGear_Async API?](#92)
- [What is the difference between NetGear_Async and NetGear?](#93)
- [Can I use Multi-Server, Bi-Directional like modes in NetGear_Async?](#94)
- [What messaging patterns and protocols are supported by NetGear_Async API?](#95)
- ["NetGear_Async is throwing `ModuleNotFoundError` on importing", Why?](#96)
- [How to use NetGear_Async with custom IP address and port?](#97)
- [How to use NetGear_Async with custom Server Source from OpenCV?](#98)
- [How to use NetGear_Async with Other gears?](#99)



&nbsp;

&nbsp;

------
------

&nbsp;

# ANSWERS

&nbsp;

&nbsp;

&nbsp;

&nbsp;

## 1

### Gears, What are these?

**Answer:** See [Gears, What are these? ➶](https://github.com/abhiTronix/vidgear/wiki#gears-what-are-these)

&nbsp;

## 2

### How to install VidGear Python Library?

**Answer:** See [Installation ➶](https://github.com/abhiTronix/vidgear/tree/testing#installation).

&nbsp;

## 3

### "I'm new to python programming", How to use vidgear in my projects?

**Answer:** I will advise to first go through following dedicated tutorial websites thoroughly and learn how OpenCV python actually works(_with examples_):

- [**PyImageSearch.com** ➶](https://www.pyimagesearch.com/) is the best resource for learning OpenCV and its Python implementation. Adrian Rosebrock provides many practical OpenCV techniques with tutorials, code examples, blogs and books at PyImageSearch.com.  I also learned a lot about computer vision methods and techniques when I started to Computer Vision. Highly recommended.

- [**learnopencv.com** ➶](https://www.learnopencv.com)  Maintained by OpenCV CEO Satya Mallick. This blog is for programmers, hackers, engineers, scientists, students and self-starters who are interested in Computer Vision and Machine Learning.

- There's also the official [**OpenCV Tutorials** ➶](https://opencv-python-tutroals.readthedocs.io/en/latest/py_tutorials/py_tutorials.html), provided by the OpenCV folks themselves.

Finally, when you're done, go through [VidGear's Wiki Documentation ➶](https://github.com/abhiTronix/vidgear/wiki) to see how VidGear works. If you run into any trouble or have any questions, then do not hesitate to then join our [Gitter ➶](https://gitter.im/vidgear/community?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge) Community channel or [report an Issue ➶](https://github.com/abhiTronix/vidgear/blob/testing/contributing.md#reporting-an-issue). Goodluck!

&nbsp;

## 4

### "VidGear is ultrafast". But How?

**Answer:** 

> VidGear is ultrafast

**Yes, but in the sense that it does video processing operation in a well-organized and most competent way possible.** For example, depending on your video file type, codecs, and the physical hardware of your machine, much of your video processing is actually being consumed by reading and decoding the next frame in the video file by [OpenCV VideoCapture API's `.read()` ➶](https://docs.opencv.org/master/d8/dfe/classcv_1_1VideoCapture.html#a473055e77dd7faa4d26d686226b292c1) function to poll another frame from your video file.

VidGear APIs in layman's words **employs python [Multi-threading ➶](https://docs.python.org/3/library/threading.html) to separate various tasks(_such as encoding, decoding_) to multiple independent threads.** Here’s what VidGear's execution timing diagram looks like:

![Threading timing diagram ➶](https://github.com/abhiTronix/Imbakup/raw/master/Images/Threading.webp)

As seen from the timing diagram, threads execute different video processing operations at the same time in the background([_daemon_ ➶](https://en.wikipedia.org/wiki/Daemon_(computing))) by overlapping the waiting times. In this way, VidGear APIs keeps on processing frames faster in background regardless of how sluggish is the main python thread in our python application is.

>Any shortcomings, and how does VidGear solve them?

This approach may have a downside too and may result in undesired effects like _frame-skipping, race-condition, etc.,_ Therefore to prevent this, we introduced exclusive [**Thread-Queue-Mode** ➶](https://github.com/abhiTronix/vidgear/wiki/Threaded-Queue-Mode#threaded-queue-mode) which utilizes thread-safe, memory efficient fixed-size [`deques` ➶](https://docs.python.org/3.8/library/collections.html#collections.deque) with approximately the same O(1) performance in either direction. A monitored `deque` always maintains a fixed-length frame buffer in the memory and blocks the thread if the queue is full, or otherwise pops out the frames synchronously and efficiently without any obstructions.

&nbsp;

## 5

### Why VidGear APIs not working for me?

**Answer:** This Wiki and the [Readme ➶](https://github.com/abhiTronix/vidgear/blob/testing/README.md) contains a lot of detailed information, please take your time to read the information. There is a heavily detailed [Changelog ➶](https://github.com/abhiTronix/vidgear/blob/testing/changelog.md) and [Release ➶](https://github.com/abhiTronix/vidgear/wiki/NetGear#release) changes. If you looking for the fastest way troubleshoot your problems, then join our [Gitter ➶](https://gitter.im/vidgear/community?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge) Community channel. If still, it doesn't work for you then [report an Issue ➶](https://github.com/abhiTronix/vidgear/blob/testing/contributing.md#reporting-an-issue).

&nbsp;

## 6

### How do I report an issue?

**Answer:** See [Reporting an Issue ➶](https://github.com/abhiTronix/vidgear/blob/testing/contributing.md#reporting-an-issue).

&nbsp;

## 7

### Can I ask my question directly without raising an issue?

**Answer:** Yes absolutely, join our [Gitter ➶](https://gitter.im/vidgear/community?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge) Community channel.

&nbsp;

## 8

### How to contribute to VidGear development?

**Answer:** See [Contribution Guidelines ➶](https://github.com/abhiTronix/vidgear/blob/testing/contributing.md).

&nbsp;


## 9

### What OSes are supported by VidGear?

**Answer:** See [Supported Systems ➶](https://github.com/abhiTronix/vidgear/tree/testing#supported-systems).

&nbsp;


## 10

### What Python versions are supported by VidGear?

**Answer:** See [Supported Python legacies ➶](https://github.com/abhiTronix/vidgear/tree/testing#supported-python-legacies).

&nbsp;

## 11

### Can I include VidGear in my project commercially or not?

**Answer:** Yes, you can, **but strictly under the Terms and Conditions given in the [VidGear License ➶](https://github.com/abhiTronix/vidgear/blob/master/LICENSE)**

&nbsp;


## 12

### "I Love using VidGear", How can I support it?

**Answer:** Thank you! :heart: [Donate ➶](https://github.com/abhiTronix/vidgear/blob/testing/contributing.md#donate-to-project-development-heart_decoration)  



&nbsp;


## 13

### What is CamGear API and what does it do?

**Answer:** CamGear supports a diverse range of video streams which can handle/control video stream almost any IP/USB Cameras, multimedia video file format (upto 4k tested), any network stream URL such as http(s), rtp, rstp, rtmp, mms, etc. In addition to this, it also supports live Gstreamer's RAW pipelines and YouTube video/livestreams URLs. For more info. see [CamGear ➶](https://github.com/abhiTronix/vidgear/wiki/CamGear#camgear-api).

&nbsp;


## 14

### How to get started with CamGear API?

**Answer:** See [CamGear Wiki with complete examples ➶](https://github.com/abhiTronix/vidgear/wiki/CamGear#camgear-api). Still in doubt, then join our [Gitter ➶](https://gitter.im/vidgear/community?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge) Community channel.

&nbsp;


## 15

### Why CamGear is throwing `RuntimeError`?

**Answer:** CamGear API will throw `RuntimeError` if source provided is Invalid. Recheck the `source` parameter value!.

&nbsp;


## 16

### How to change OpenCV source backend in CamGear API?

**Answer:** See [Parameters and Attributes ➶](https://github.com/abhiTronix/vidgear/wiki/CamGear#parameters-and-attributes-wrench). Its, `backend`(int) parameter sets the backend of the source. Its value can be for e.g. `backend = cv2.CAP_DSHOW` in case of Direct Show input.

&nbsp;


## 17

### How to get framerate of the source?

**Answer:** CamGear's `framerate` class variable can be used to retrieve framerate of the input video stream.  See [this example ➶](https://github.com/abhiTronix/vidgear/wiki/Compression-Mode:-FFmpeg#3-writegearcompression-mode-control-framerate).

&nbsp;


## 18

### How to open `http(s), rtp, rstp, rtmp, mms` like network streams?

**Answer:** Just give your stream URL directly to CamGear's `source` parameter. See [this example ➶](https://github.com/abhiTronix/vidgear/blob/36aef0a54fe2094b8e1ba45cedb3271f9c4ed349/vidgear/tests/videocapture_tests/test_camgear.py#L168).

&nbsp;


## 19

### How to open Gstreamer pipeline in vidgear?

**Answer:** CamGear API supports GStreamer Pipeline. Note ***that needs your OpenCV to have been built with GStreamer support***, you can check this with `print(cv2.getBuildInformation())` python command and check output if contains something similar as follows:

 ```bash
   Video I/O:
  ...
      GStreamer:                   
        base:                      YES (ver 1.8.3)
        video:                     YES (ver 1.8.3)
        app:                       YES (ver 1.8.3)
 ...
 ```

Also finally, be sure videoconvert outputs into BGR format. For example as follows:

 ```python
 stream = CamGear(source='udpsrc port=5000 ! application/x-rtp,media=video,payload=96,clock-rate=90000,encoding-name=H264, ! rtph264depay ! decodebin ! videoconvert ! video/x-raw, format=BGR ! appsink').start()
 ```

&nbsp;


## 20

### How to set webcam resolution?

**Answer:** See [this example ➶](https://github.com/abhiTronix/vidgear/wiki/CamGear#3-camgear-api-with-variable-properties).

&nbsp;


## 21

### How to play YouTube Live Stream and Video in CamGear API?

**Answer:** See [this example ➶](https://github.com/abhiTronix/vidgear/wiki/CamGear#2-camgear-api-with-live-youtube-piplineing-using-video-url).

&nbsp;

## 22

### Can I play 4k video with vidgear?

**Answer:** Yes, you can if your system supports it. It proven by our [playback benchmarking test](https://github.com/abhiTronix/vidgear/blob/testing/vidgear/tests/benchmark_tests/test_benchmark_playback.py).

&nbsp;

## 23

### How to use Color Manipulation feature?

**Answer:** See [Colorspace Manipulation Wiki ➶](https://github.com/abhiTronix/vidgear/wiki/Colorspace-Manipulation#colorspace-manipulation-for-videocapture-gears).

&nbsp;

## 24

### How to synchronize between two cameras?

**Answer:** See [this comment ➶](https://github.com/abhiTronix/vidgear/issues/1#issuecomment-473943037).

&nbsp;

## 25

### Can I use GPU to decode the video?

**Answer:** See [this comment ➶](https://github.com/abhiTronix/vidgear/issues/69#issuecomment-551112764).

&nbsp;


## 26

### What is WriteGear API and what does it do?

**Answer:** WriteGear handles various powerful Writer Tools that provide us the freedom to do almost anything imagine with multimedia files. For more info. see [WriteGear ➶](https://github.com/abhiTronix/vidgear/wiki/WriteGear#writegear-api).

&nbsp;

## 27

### How to get started with WriteGear API?

**Answer:** See [WriteGear Wiki with complete examples ➶](https://github.com/abhiTronix/vidgear/wiki/WriteGear#writegear-api). Still in doubt, then join our [Gitter ➶](https://gitter.im/vidgear/community?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge) Community channel.

&nbsp;


## 28

### Why there are two modes in WriteGear and how to enable them?

**Answer:** **WriteGear primarily operates in the following two modes, since both modes has its unique advantages:**

  * **Compression Mode:** In this mode, WriteGear utilizes [**`FFmpeg's`**](https://ffmpeg.org/) inbuilt encoders to encode lossless multimedia files. It provides us the ability to exploit almost any available parameters available within FFmpeg, with so much ease and flexibility and while doing that it robustly handles all errors/warnings quietly. **You can find more about this mode [here](https://github.com/abhiTronix/vidgear/wiki/Compression-Mode:-FFmpeg)**.

  * **Non-Compression Mode:** In this mode, WriteGear utilizes basic OpenCV's inbuilt [**VideoWriter API**](https://docs.opencv.org/3.4/d8/dfe/classcv_1_1VideoCapture.html). Similar to compression mode, WriteGear also supports all parameters manipulation available within OpenCV's VideoWriter API. But this mode lacks the ability to manipulate encoding parameters and other important features like video compression, audio encoding, etc. **You can learn about this mode [here](https://github.com/abhiTronix/vidgear/wiki/Non-Compression-Mode:-OpenCV)**.

&nbsp;

## 29

### Why WriteGear is throwing `ValueError`?

**Answer:** **DO NOT** feed frames to WriteGear with different dimensions or channels!, otherwise WriteGear will exit with `ValueError`.

&nbsp;


## 30

### Why WriteGear is switching to Non-compression Mode, even if it is not enable?

**Answer:** **In case WriteGear API fails to detect valid FFmpeg executables** on your system(_even if Compression Mode is enabled_), **it will automatically fallback to Non-Compression Mode.** *Follow this [WIKI Page](FFmpeg-Installation) for FFmpeg installation.*

&nbsp;

## 31

### How to install and configure FFmpeg correctly on my machine?

**Answer:** See [Installing FFmpeg binaries for VidGear ➶](https://github.com/abhiTronix/vidgear/wiki/FFmpeg-Installation#installing-ffmpeg-binaries-for-vidgear).

&nbsp;

## 32

### How to use WriteGear with OpenCV directly?

**Answer:** 

In Compression Mode: See [this example ➶](https://github.com/abhiTronix/vidgear/wiki/Compression-Mode:-FFmpeg#3-writegear-apicompression-mode-with-opencv-directly).
In Non-Compression Mode: See [this example ➶](https://github.com/abhiTronix/vidgear/wiki/Non-Compression-Mode:-OpenCV#2-writegear-classnon-compression-mode-with-opencv-directly).


&nbsp;

## 33

### What FFmpeg encoders, features and parameters are supported by WriteGear in compression mode?

**Answer:** See [Output Parameters ➶](https://github.com/abhiTronix/vidgear/wiki/Compression-Mode:-FFmpeg#output-parameterscompression-mode-only).

&nbsp;

## 34

### What OpenCV FOURCC, features and parameters are supported by WriteGear in non-compression mode?

**Answer:** See [Output Parameters ➶](https://github.com/abhiTronix/vidgear/wiki/Non-Compression-Mode:-OpenCV#output-parametersnon-compression-mode-only).

&nbsp;

## 35

### Why this FOURCC is not working in non-compression mode?

**Answer:** Remember not all the FOURCC and Video extensions are compatible and supported by OpenCV VideoWriter Class. You’ll need to try different combinations of FourCC and file extensions. Furthermore, OpenCV does not return any helpful error messages regarding this problem, so it’s pretty much based on _trial and error_.

&nbsp;

## 36

### Are RGB frames are supported by WriteGear?

**Answer:** Yes, See [this example ➶](https://github.com/abhiTronix/vidgear/wiki/Compression-Mode:-FFmpeg#2-writegearcompression-mode-with-rgb-mode).

&nbsp;

## 37

### How to control output video framerate in compression mode?

**Answer:** ** along with `"-input_framerate"` as follows:**

See this [this example ➶](https://github.com/abhiTronix/vidgear/wiki/Compression-Mode:-FFmpeg#3-writegearcompression-mode-control-framerate).

If that doesn't works then define your writer along with `-r`  FFmpeg parameter as follows:

```python
output_params = {"-input_framerate":60, "-r":60, "-vcodec":"h264","-crf": 5, "-preset": "ultrafast","-profile:v":"high"} #define (Codec,CRF,preset)

writer = WriteGear(output_filename="out.mp4", compression_mode = True, logging =True, **output_params)
```

***:warning: Make sure you must set value of `-r` and `-input_framerate` parameter equal or less than your source framerate.***


&nbsp;


## 38

### Can I pass my custom FFmpeg commands directly in WriteGear API?

**Answer:** Yes, See [Custom FFmpeg Commands in WriteGear API ➶](https://github.com/abhiTronix/vidgear/wiki/Custom-FFmpeg-Commands-in-WriteGear-API#custom-ffmpeg-commands-in-writegear-api).

&nbsp;

## 39

### How to use specific hardware encoder in WriteGear?

**Answer:** See [this example ➶](https://github.com/abhiTronix/vidgear/wiki/Compression-Mode:-FFmpeg#1-use-hardware-encoders-with-writegear-apicompression-mode).

&nbsp;


## 40

### How to add live audio to WriteGear?

**Answer:** See [this example wiki ➶](https://github.com/abhiTronix/vidgear/wiki/Working-with-Audio#live-audio-input-to-writegear-class).

&nbsp;


## 41

### How to separate and merge audio from/to video?

**Answer:** See [these examples ➶](https://github.com/abhiTronix/vidgear/wiki/Custom-FFmpeg-Commands-in-WriteGear-API#a-basic-example-separating-audio-from-a-video).

&nbsp;


## 42

### Can I write frames to the network with WriteGear?

**Answer:** No, not yet. See other vidgear's [Network gears instead ➶](https://github.com/abhiTronix/vidgear/wiki#gears-what-are-these)

&nbsp;


## 43

### What FFmpeg encoders, features and parameters are supported by WriteGear in compression mode?

**Answer:** WriteGear allows us to exploit almost all available parameters(`framerate, bitrate, codecs, format, and size, etc.`) supported by FFmpeg, effortlessly and flexibly. To provide this functionality, WriteGear contains `**output_param` dictionary parameter, [see its usage here ➶](https://github.com/abhiTronix/vidgear/wiki/Compression-Mode:-FFmpeg#output-parameterscompression-mode-only)

Best of all, WriteGear grants the freedom to play with any FFmpeg parameter with its exclusive custom Command function(see this [example wiki ➶](https://github.com/abhiTronix/vidgear/wiki/Custom-FFmpeg-Commands-in-WriteGear-API#custom-ffmpeg-commands-in-writegear-api)), while handling all errors robustly.

If an FFmpeg feature/parameter doesn't work for you then [report an issue ➶](https://github.com/abhiTronix/vidgear/wiki/Reporting-Issue#report-the-issue).

&nbsp;

## 44

### What is NetGear API and what does it do?

**Answer:** NetGear is exclusively designed to transfer video frames & data synchronously (Pair & Request/Reply) as well as asynchronously (Publish/Subscribe) between various interconnecting systems over the network in real-time. For more info. see [NetGear ➶](https://github.com/abhiTronix/vidgear/wiki/netgear#netgear-api).

&nbsp;

## 45

### How to get started with NetGear API?

**Answer:** See [NetGear Wiki with complete examples ➶](https://github.com/abhiTronix/vidgear/wiki/netgear#netgear-api). Still in doubt, then join our [Gitter ➶](https://gitter.im/vidgear/community?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge) Community channel.

&nbsp;

## 46

### What messaging patterns and protocols are supported by NetGear API?

**Answer:** NetGear as of now **seamlessly supports three ZeroMQ messaging patterns:** 
* [**`zmq.PAIR`**](https://learning-0mq-with-pyzmq.readthedocs.io/en/latest/pyzmq/patterns/pair.html) _(ZMQ Pair Pattern)_ 
* [**`zmq.REQ/zmq.REP`**](https://learning-0mq-with-pyzmq.readthedocs.io/en/latest/pyzmq/patterns/client_server.html) _(ZMQ Request/Reply Pattern)_
* [**`zmq.PUB/zmq.SUB`**](https://learning-0mq-with-pyzmq.readthedocs.io/en/latest/pyzmq/patterns/pubsub.html) _(ZMQ Publish/Subscribe Pattern)_

whereas the **supported protocol are:** _**`tcp` and `ipc`**_.

&nbsp;


## 47

### What are different modes of operations in NetGear API?

**Answer:** See [Modes of Operation ➶](https://github.com/abhiTronix/vidgear/wiki/netgear#modes-of-operation).

&nbsp;


## 48

### How to receive frames from multiple Servers at the same time through NetGear API?

**Answer:** See [Multi-Server Mode for NetGear API ➶](https://github.com/abhiTronix/vidgear/wiki/Multi-Server-Mode-for-NetGear-API#multi-server-mode-for-netgear-api).

&nbsp;



## 49

### How to send data along with frames in Multi-Server Mode?

**Answer:** See [this example ➶](https://github.com/abhiTronix/vidgear/wiki/Multi-Server-Mode-for-NetGear-API#2-advanced-multi-server-mode-implementation-with-custom-message-transfer-and-filter-support).

&nbsp;


## 50

### How to use enable Encryption and Authentication in NetGear API?

**Answer:** See [Secure Mode: Authentication & Data Encryption in NetGear API ➶](https://github.com/abhiTronix/vidgear/wiki/Secure-Mode:-Authentication-&-Data-Encryption-in-NetGear-API#secure-mode-authentication--data-encryption-in-netgear-api).

&nbsp;


## 51

### How to send custom data along with frames bi-directionally in NetGear API?

**Answer:** See [Bi-directional Mode: Bidirectional Data Transfer in NetGear API ➶](https://github.com/abhiTronix/vidgear/wiki/Bidirectional-Mode:-Bidirectional-Data-Transfer-in-NetGear-API#bi-directional-mode-bidirectional-data-transfer-in-netgear-api).

&nbsp;


## 52

### What kind of data can be sent bi-directionally in bi-directional mode?

**Answer:** Bi-directional Mode support for sending data of any datatype, but it will lead to additional LATENCY depending upon the size/amount of the data being transfer bidirectionally. User discretion is advised.

&nbsp;


## 53

### How to send frames faster using frame compression in NetGear API?

**Answer:** NetGear API now supports real-time frame Encoding/Decoding compression capabilities for optimizing performance while sending the frames of large size directly over the network by encoding the frame before sending it and decoding it on the client's end automatically all in real-time. See [Frame Encoding/Decoding Compression capabilities for NetGear API ➶](https://github.com/abhiTronix/vidgear/wiki/Compression-in-NetGear-API#frame-encodingdecoding-compression-capabilities-for-netgear-api).

&nbsp;


## 54

### Which compression format is the fastest for NetGear API?

**Answer:** According to an [answer](https://answers.opencv.org/question/207286/why-imencode-taking-so-long/?answer=211496#post-id-211496):

The time varies for encoding in different format as follows:
**Time Calculations  while encoding:**
(A) Encoding with bmp : 20-40ms
(B) Encoding with jpg : 50-70 ms
(C) Encoding with png: 200-250ms 

Despite `bmp` is fasted, I think using `jpg` will be suitable  for encoding since optimized turbojpeg is now a part of OpenCV  binaries. But I'll gave user the choice to choose the best for them.

&nbsp;


## 55

### How to use NetGear API with OpenCV frames directly?

**Answer:** See [this example ➶](https://github.com/abhiTronix/vidgear/wiki/NetGear#usage-with-opencv-library).

&nbsp;


## 56

### Why NetGear API not working correctly?

**Answer:** To Use NetGear API correctly:

* Follow this [Dedicated NetGear Wiki ➶](https://github.com/abhiTronix/vidgear/wiki/NetGear#netgear-api)
* Checkout [PyZmq Docs ➶](https://zeromq.github.io/pyzmq/)
* Check if settings/parameter at Server end exactly match with settings/parameters at Client(s) end(_except `receive_mode` boolean parameter_) and vice-versa.
* Check if only either of two functions (_i.e. `send()` and `recv()`_) is being accessed at any given instance in your application code, based on mode currently activated. 

If still it doesn't work for you then [report an issue ➶](https://github.com/abhiTronix/vidgear/blob/testing/contributing.md#reporting-an-issue).

&nbsp;


## 57

### Why NetGear is slow?

**Answer:** *Here are few tips/hacks that may help you in improving speed significantly:*

1. **Use latest Testing branch:** I've introduced several optimizations and bugfixes in latest VidGear's `testing` branch. **So be sure to clone and install vidgear as follows:**

    ```sh
    git clone git clone https://github.com/abhiTronix/vidgear.git
    cd vidgear
    git checkout testing
    sudo pip3 install .
    cd
    ```

2. **Update ZmQ to latest:** Update your `pyzmq` lib as follows:

    ```sh
    sudo pip3 install -U pyzmq
    ``` 

3. **Use PUB/SUB pattern if you're live streaming**: Remember to use [**Publisher/Subscriber pattern**](https://learning-0mq-with-pyzmq.readthedocs.io/en/latest/pyzmq/patterns/pubsub.html) only for asynchronous high-speed messaging/transmission. Other messaging patterns such as Pair & Client/Server are only useful for slower synchronous transmission. You can set parameter [`pattern=2` during NetGear class initialization](https://github.com/abhiTronix/vidgear/wiki/NetGear#parameters-and-attributes-wrench) in your code to activate Publisher/Subscriber pattern.

4. **Use Wired connection instead of Wireless connection**: Remember typical 802.11g Wireless has a theoretical maximum of 54Mbps. Typical wired 10/100/1000 Ethernet has a theoretical maximum of 100 Gbps. So in theory wired is faster. However, these speeds are only on your local network. So chose your network configuration wisely.

5. **Compress your image/frame before transmission:** Try [Frame Encoding/Decoding Compression capabilities for NetGear API ➶](https://github.com/abhiTronix/vidgear/wiki/Compression-in-NetGear-API#frame-encodingdecoding-compression-capabilities-for-netgear-api).


***Finally, if nothing works, then, switch to more faster and efficient [**NetGear_Async ➶**](https://github.com/abhiTronix/vidgear/wiki/NetGear_Async#netgear_async-api)***

&nbsp;


## 58

### How to use real-time Video Stabilization?

**Answer:** See [Real-time Video Stabilization ➶](https://github.com/abhiTronix/vidgear/wiki/Real-time-Video-Stabilization#real-time-video-stabilization).

&nbsp;


## 59

### How much latency in Stabilization you would typically expect for a live video feed?

**Answer:** See [Attributes and Parameters](https://github.com/abhiTronix/vidgear/wiki/Stabilizer-Class#attributes-and-parameters-wrench), where `smoothing_radius` parameter controls the latency. It handles the quality of stabilization at the expense of latency and sudden panning. Larger its value, less will be panning, more will be latency and vice-versa.

&nbsp;

## 60

### How to remove black borders in output video after stabilizing it?

**Answer:** See [Attributes and Parameters](https://github.com/abhiTronix/vidgear/wiki/Stabilizer-Class#attributes-and-parameters-wrench), where `crop_n_zoom` (bool) parameter enables the feature where it crops and zooms frames(to original size) to reduce the black borders from stabilization being too noticeable _(similar to the feature available in Adobe AfterEffects)_. It works in conjunction with the `border_size` parameter, i.e. when this parameter is enabled border_size will be used for cropping border instead of making them. Its default value is False.

&nbsp;

## 61

### How to save Stabilized video?

**Answer:** See [this example ➶](https://github.com/abhiTronix/vidgear/wiki/Real-time-Video-Stabilization#3-real-time-stabilization-with-other-gears).

&nbsp;

## 62

### How to use Stabilizer directly with OpenCV?

**Answer:** See [this example ➶](https://github.com/abhiTronix/vidgear/wiki/Real-time-Video-Stabilization#2-using-stabilizer-class-directly-with-opencv).

&nbsp;

## 63

### Why stabilization is not working for my video?

**Answer:** The VidGear stabilizer may not perform well against High-frequency jitter in video. Use at your own risk! Also, check if increasing `smoothing_radius` helps, but it will add latency too.

&nbsp;

## 64

### What is PiGear API and what does it do?

**Answer:** _PiGear is similar to CamGear but exclusively made to support various Raspberry Pi Camera Modules (such as [OmniVision OV5647 Camera Module](https://github.com/techyian/MMALSharp/wiki/OmniVision-OV5647-Camera-Module) and [Sony IMX219 Camera Module](https://github.com/techyian/MMALSharp/wiki/Sony-IMX219-Camera-Module))_. For more info. see [PiGear ➶](https://github.com/abhiTronix/vidgear/wiki/PiGear#pigear-api).

&nbsp;

## 65

### How to get started with PiGear API?

**Answer:** See [PiGear Wiki with complete examples ➶](https://github.com/abhiTronix/vidgear/wiki/PiGear#pigear-api). Still in doubt, then join our [Gitter ➶](https://gitter.im/vidgear/community?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge) Community channel.

&nbsp;

## 66

### Why my camera module is not detected by PiGear?

**Answer:** Make sure to [enable Raspberry Pi hardware-specific settings ➶](https://picamera.readthedocs.io/en/release-1.13/quickstart.html) prior using this API. Also recheck your Camera Module's ribbon-cable, if it damaged or broken somehow.

&nbsp;

## 67

### Why PiGear is throwing `SystemError`?

**Answer:** This means your Raspberry Pi ribbon-cable is NOT connected properly to your Camera Module, or damaged or both. 
&nbsp;

## 68

### How to change Camera Module settings in PiGear?

**Answer:** See [this example ➶](https://github.com/abhiTronix/vidgear/wiki/PiGear#2-pigear-api-with-variable-properties).

&nbsp;


## 69

### "Video output is too dark with PiGear", Why?

**Answer:** This means [`**options`](https://github.com/abhiTronix/vidgear/wiki/PiGear#attributes-and-parameters-wrench) parameter values are missing or incorrect. Kindly see [picamera docs](https://picamera.readthedocs.io/en/release-1.13/api_camera.html) for available parameters and the most important parameter is [`sensor_mode`](https://picamera.readthedocs.io/en/release-1.13/api_camera.html#picamera.PiCamera.sensor_mode) and [`exposure_mode`](https://picamera.readthedocs.io/en/release-1.13/api_camera.html#picamera.PiCamera.exposure_mode), try changing there value. Also, maybe your `framerate` value is too high during PiGear initialization, try lowering it.

&nbsp;


## 70

### How to select camera index with PiGear in Pi Compute modules with two RPi cameras?

**Answer:** See [Attributes and Parameters](https://github.com/abhiTronix/vidgear/wiki/PiGear#attributes-and-parameters-wrench), where `camera_num` (*integer*) parameter selects the camera module index that will be used by API. **Its default value is `0` and :warning: shouldn't be altered until unless if you using [Raspberry Pi 3/3+ compute module](https://www.raspberrypi.org/products/compute-module-3/) in your project along with multiple camera modules.** Furthermore, Its value can only be greater than zero, otherwise, it will throw `ValueError` for any negative value.

&nbsp;

## 71

### What is ScreenGear API and what does it do?

**Answer:** ScreenGear API act as Screen Recorder, that can grab frames from your monitor in real-time either by define an area on the computer screen or fullscreen at the expense of insignificant latency. It also provide seamless support for capturing frames from multiple monitors. For more info. see [ScreenGear ➶](https://github.com/abhiTronix/vidgear/wiki/ScreenGear#screengear-api).

&nbsp;

## 72

### How to get started with ScreenGear API?

**Answer:** See [ScreenGear Wiki with complete examples ➶](https://github.com/abhiTronix/vidgear/wiki/ScreenGear#screengear-api). Still in doubt, then join our [Gitter ➶](https://gitter.im/vidgear/community?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge) Community channel.

&nbsp;

## 73

### How to define area on screen with ScreenGear?

**Answer:** See [this example ➶](https://github.com/abhiTronix/vidgear/wiki/ScreenGear#2-screengear-with-flexible-parameter-control).

&nbsp;


## 74

### How to record video from all connected screens?

**Answer:** In ScreenGear, [`monitor`](https://github.com/abhiTronix/vidgear/wiki/ScreenGear#parameters-and-attributes-wrench) (int) parameter sets the index of the monitor where to grab a frame from. If its value is `0`, it will record from all monitors. More information can be found [here  ➶](https://python-mss.readthedocs.io/api.html#mss.tools.mss.base.MSSMixin.monitors).

&nbsp;


## 75

### How to save recorded video?

**Answer:** See [this example ➶](https://github.com/abhiTronix/vidgear/wiki/ScreenGear#3-screengear-with-writegear-api).

&nbsp;

## 76

### What is WebGear API and what does it do?

**Answer:** WebGear is a powerful ASGI Video Streamer API, that transfers live video frames to any web browser on the network in real-time. For more info. see [WebGear ➶](https://github.com/abhiTronix/vidgear/wiki/WebGear#webgear-api).

&nbsp;

## 77

### How to get started with WebGear API?

**Answer:** See [WebGear Wiki with complete examples ➶](https://github.com/abhiTronix/vidgear/wiki/WebGear#webgear-api). Still in doubt, then join our [Gitter ➶](https://gitter.im/vidgear/community?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge) Community channel.

&nbsp;

## 78

### "WebGear is throwing `ModuleNotFoundError` on importing", Why?

**Answer:** This error means, vidgear is installed **WITHOUT Asyncio support**. For enabling this, See [Available Installation Options ➶](https://github.com/abhiTronix/vidgear/tree/testing#available-installation-options).

&nbsp;

## 79

### Can WebGear work without Internet?

**Answer:** Yes, but it still need Internet only once, during [Data-Files Auto-Generation](https://github.com/abhiTronix/vidgear/wiki/WebGear#data-files-auto-generation-workflow) to download default data-files.

&nbsp;

## 80

### Can I run WebGear from terminal?

**Answer:** Yes, see [this example ➶](https://github.com/abhiTronix/vidgear/wiki/WebGear#b-from-terminal-command-line).

&nbsp;

## 81

### How can I add/mount my custom folder to WebGear Routing Tables?

**Answer:** See [this example ➶](https://github.com/abhiTronix/vidgear/wiki/Advanced-WebGear-API-Usage#b1-using-webgear-with-custom-mounting-points).

&nbsp;

## 82

### How can I add my custom WebPage to WebGear Routing Tables?

**Answer:** See [this example ➶](https://github.com/abhiTronix/vidgear/wiki/Advanced-WebGear-API-Usage#b2-using-webgear-with-custom-webpages-routes).

&nbsp;


## 83

### Can I delete/rename the WebGear default data?

**Answer:** Yes, WebGear gives us complete freedom of altering data files generated in Auto-Generation Process, But you've follow [these Rules ➶](https://github.com/abhiTronix/vidgear/wiki/Advanced-WebGear-API-Usage#c-altering-data-files-scissors).

&nbsp;


## 84

### Can I manipulate frames before sending it to Webgear Server?

**Answer:** Yes, See [this comment ➶](https://github.com/abhiTronix/vidgear/issues/111#issuecomment-593053564).

&nbsp;

## 85

### How to send OpenCV frames directly to Webgear Server?

**Answer:** Here's the trick to do it:

**Step-1:** First run any WebGear example to trigger the [auto-generation process](https://github.com/abhiTronix/vidgear/wiki/WebGear#auto-generation-process). The default generated will be saved at `$HOME/.vidgear` directory of your machine.

**Step-2: Build your own Frame Producer Route:** create script code which must look something like this:
  ```python
    #import necessary libs
    import uvicorn, asyncio, cv2
    from starlette.routing import Route
    from vidgear.gears.asyncio import WebGear
    from vidgear.gears.asyncio.helper import reducer
    from starlette.responses import StreamingResponse

    stream = cv2.VideoCapture("/home/foo/foo.avi") # define your own video source here

    #initialize WebGear app with same source
    web = WebGear(source = "/home/foo/foo.avi", logging = True) #also enable `logging` for debugging 

    #create your own frame producer
    async def my_frame_producer():
      # loop over frames
      while True:
        #read frame from provided source
        (grabbed,  frame) = stream.read()
        #break if NoneType
        if not grabbed: break


        #do something with frame here


        #reducer frames size if you want more performance otherwise comment this line
        frame = reducer(frame, percentage = 50) #reduce frame by 50%
        #handle JPEG encoding
        encodedImage = cv2.imencode('.jpg', frame)[1].tobytes()
        #yield frame in byte format
        yield  (b'--frame\r\nContent-Type:image/jpeg\r\n\r\n'+encodedImage+b'\r\n')
        await asyncio.sleep(0.01)


    #now create your own streaming response server
    async def video_server(scope):
      assert scope['type'] == 'http'
      return StreamingResponse(my_frame_producer(), media_type='multipart/x-mixed-replace; boundary=frame') #add your frame producer



    #append new route to point your own streaming response server created above
    web.routes.append(Route('/my_frames', endpoint=video_server)) #new route for your frames producer will be `{address}/my_frames`

    #run this app on Uvicorn server at address http://0.0.0.0:8000/
    uvicorn.run(web(), host='0.0.0.0', port=8000)

    #close app safely
    web.shutdown()
  ```

**Step-3: Change Webpage address in your own HTML file:** Go to `$HOME/.vidgear/templates` directory of your machine and **change the line -> `25` on `index.html` file**:

**From:**
`<p class="lead"><img src="/video" class="img-fluid" alt="Feed"></p>`
**To:**
`<p class="lead"><img src="/my_frames" class="img-fluid" alt="Feed"></p>`


**Final Step:** Run the above script and see output at address http://0.0.0.0:8000/ on your browser. 

&nbsp;

## 86

### How to use WebGear with other Gears?

**Answer:** See [these examples ➶](https://github.com/abhiTronix/vidgear/wiki/Advanced-WebGear-API-Usage#d-bonus).

&nbsp;

## 87

### Can I re-download default data in WebGear?

**Answer:** Yes, Either you can delete default data-files manually OR You can also force trigger the Auto-generation process to overwrite existing data-files using `overwrite_default_files` dictionary attribute of WebGear API. Remember only downloaded default data-files will be overwritten in this process, and any other file/folder will NOT be affected.

&nbsp;


## 88

### Can I change default data folder?

**Answer:** Yes, You can also use WebGear's `custom_data_location` dictionary attribute to change/alter default location path to somewhere else.

&nbsp;


## 89

### "WebGear is too slow on my browser", How can I make it run faster?

**Answer:** See these [Performance Tweaks ➶](https://github.com/abhiTronix/vidgear/wiki/Advanced-WebGear-API-Usage#a-performance-tweaks-racing_car).

&nbsp;


## 90

### What Browsers are supported WebGear API?

**Answer:** All modern browser with Java script support are supported by WebGear.

&nbsp;

## 91

### What is NetGear_Async API and what does it do?

**Answer:** NetGear_Async is an asynchronous videoframe messaging framework built on AsyncIO ZmQ and powered by high-performance asyncio event loop called uvloop to achieve unmatchable high-speed and lag-free video streaming over the network with minimal resource constraint. Basically, this API is able to transfer thousands of frames in just a few seconds without causing any significant load on your system. For more info. see [NetGear_Async ➶](https://github.com/abhiTronix/vidgear/wiki/NetGear_Async#netgear_async-api).

&nbsp;

## 92

### How to get started with NetGear_Async API?

**Answer:** See [NetGear_Async Wiki with complete examples ➶](https://github.com/abhiTronix/vidgear/wiki/NetGear_Async#netgear_async-api). Still in doubt, then join our [Gitter ➶](https://gitter.im/vidgear/community?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge) Community channel.

&nbsp;


## 93

### What is the difference between NetGear_Async and NetGear?

**Answer:** 

* **NetGear:** is exclusively designed to transfer video frames & data synchronously as well as asynchronously between various interconnecting systems over the network in real-time. This is achieved by implementing a high-level wrapper around PyZmQ python library that contains python bindings for ZeroMQ - a high-performance asynchronous distributed messaging library that aim to be used in distributed or concurrent applications. 

* **NetGear_Async:** is an asynchronous videoframe messaging framework built on AsyncIO ZmQ and powered by high-performance asyncio event loop called uvloop to achieve unmatchable high-speed and lag-free video streaming over the network with minimal resource constraint.


**Basic Difference:** 
_NetGear_Async is way faster and memory efficient but has less feature than NetGear API. On the other hand, NetGear API provides a lot of High-Performance modes like features but is slower and way less memory efficient._

&nbsp;

## 94

### Can I use Multi-Server, Bi-Directional like modes in NetGear_Async?

**Answer:** No, NetGear_Async does NOT provide support for any NetGear Exclusive modes yet.

&nbsp;

## 95

### What messaging patterns and protocols are supported by NetGear_Async API?

**Answer:** * 

**NetGear_AsyncSupports [all four ZeroMQ messaging patterns](#attributes-and-parameters-wrench):** 

  - [`zmq.PAIR`](https://learning-0mq-with-pyzmq.readthedocs.io/en/latest/pyzmq/patterns/pair.html) _(ZMQ Pair Pattern)_
  - [`zmq.REQ/zmq.REP`](https://learning-0mq-with-pyzmq.readthedocs.io/en/latest/pyzmq/patterns/client_server.html) _(ZMQ Request/Reply Pattern)_
  - [`zmq.PUB/zmq.SUB`](https://learning-0mq-with-pyzmq.readthedocs.io/en/latest/pyzmq/patterns/pubsub.html) _(ZMQ Publish/Subscribe Pattern)_ 
  - [`zmq.PUSH/zmq.PULL`](https://learning-0mq-with-pyzmq.readthedocs.io/en/latest/pyzmq/patterns/pushpull.html#push-pull) _(ZMQ Push/Pull Pattern)_

* **Supported protocol are:** `tcp` and `ipc`.

&nbsp;


## 96

### "NetGear_Async is throwing `ModuleNotFoundError` on importing", Why?

**Answer:** This error means, vidgear is installed **WITHOUT Asyncio support**. For enabling this, See [Available Installation Options ➶](https://github.com/abhiTronix/vidgear/tree/testing#available-installation-options).


&nbsp;


## 97

### How to use NetGear_Async with custom IP address and port?

**Answer:** See [this example ➶](https://github.com/abhiTronix/vidgear/wiki/NetGear_Async#1-use-netgear_async-with-flexible-parameter-control).

&nbsp;

## 98

### How to use NetGear_Async with custom Server Source from OpenCV?

**Answer:** See [this example ➶](https://github.com/abhiTronix/vidgear/wiki/NetGear_Async#2-use-netgear_async-with-custom-server-source-using-opencv). 

&nbsp;

## 99

### How to use NetGear_Async with Other gears?

**Answer:** See [this example ➶](https://github.com/abhiTronix/vidgear/wiki/NetGear_Async#3-use-netgear_async-with-other-gears).


&nbsp;