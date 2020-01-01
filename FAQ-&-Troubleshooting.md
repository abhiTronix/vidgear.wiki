<h1 align="center">
  <img src="https://abhitronix.github.io/img/vidgear/vidgear logo.svg" alt="VidGear Logo" width="50%"/>
</h1>

### Frequently Asked Questions:

0. [What is VidGear?](#0-what-is-vidgear)
1. [Gears, What are these?](#1-gears-what-are-these)
2. ["VidGear is ultrafast". But How?](#2-vidgear-is-ultrafast-but-how)
3. [How to synchronize between two cameras?](#3-how-to-synchronize-between-two-cameras)
4. [How to set webcam resolution?](#4-how-to-set-webcam-resolution)
5. [How to add live audio to WriteGear?](#5-how-to-add-live-audio-to-writegear)
6. [How to use specific hardware encoder in WriteGear?](#6-how-to-use-specific-hardware-encoder-in-writegear)
7. [How to play YouTube Live Stream with CamGear?](#7-how-to-play-youtube-live-stream-with-camgear)
8. [How to use Color Manipulation in CamGear?](#8-how-to-use-color-manipulation-in-camgear)
9. [How to use real-time Video Stabilization?](#9-how-to-use-real-time-video-stabilization)
10. [How to install OpenCV and FFmpeg correctly?](#10-what-ffmpeg-features-are-supported-by-writegear)
11. [What FFmpeg features are supported by WriteGear?](#11-what-ffmpeg-features-are-supported-by-writegear)
12. [How to receive frames & data from multiple Servers at the same time through NetGear API?](#12-how-to-receive-frames--data-from-multiple-servers-at-the-same-time-through-netgear-api)
13. [How to use ZeroMQ Security Encryption and Authentication in NetGear API?](#13-how-to-use-zeromq-security-encryption-and-authentication-in-netgear-api)
14. [Why NetGear API not working correctly?](#14-why-netgear-api-not-working-correctly)
15. [What OS are supported by VidGear?](#15-what-os-are-supported-by-vidgear)
16. [What python version supported by VidGear?](#16-what-python-version-supported-by-vidgear)
17. [Why VidGear APIs not working for me?](#17-why-vidgear-apis-not-working-for-me)
18. [How to contribute to VidGear?](#18-how-to-contribute-to-vidgear)
19. [How do I report an issue?](#19-how-do-i-report-an-issue)
20. [How to install VidGear Python Library?](#20-how-to-install-vidgear-python-library)
21. [Can I use VidGear API in my project commercially?](#21-can-i-use-vidgear-api-in-my-project-commercially)

----

### 0. What is VidGear?
**Answer:** See [What is VidGear?](https://github.com/abhiTronix/vidgear/wiki#what-is-vidgear)

&nbsp;

### 1. Gears, What are these?
**Answer:** See [Gears, What are these?](https://github.com/abhiTronix/vidgear/wiki#gears-what-are-these)

&nbsp;

### 2. "VidGear is ultrafast". But How?

**Answer:** 

> VidGear is ultrafast

**Yes, but in the sense that it does video processing operation in a well-organized and most competent way possible.** For example, depending on your video file type, codecs, and the physical hardware of your machine, much of your video processing is actually being consumed by reading and decoding the next frame in the video file by [OpenCV VideoCapture API's `.read()`](https://docs.opencv.org/master/d8/dfe/classcv_1_1VideoCapture.html#a473055e77dd7faa4d26d686226b292c1) function to poll another frame from your video file.

> How VidGear APIs actually does everything?

VidGear APIs in simple words **uses [_Multithreading_](https://docs.python.org/3/library/threading.html) to seperate various video processing operations (_such as encoding & decoding frames_) to multiple independent threads!** Here’s what its execution timing diagram looks like:

![Threading timing diagram](https://github.com/abhiTronix/Imbakup/raw/master/Images/Threading.webp)

These multiple threads open multiple video processing operations at the same time in the background([_daemon_](https://en.wikipedia.org/wiki/Daemon_(computing))), allowing your program to overlap the waiting times and get the final output faster! In this way, VidGear APIs keeps on processing frames faster in background regardless of how sluggish is our main python thread is.

> What are its shortcomings?

This approach may have a downside too and may result in undesired effects like _frame-skipping, race-condition, etc.,_ Therefore to prevent this, we introduced exclusive [**Thread-Queue-Mode**](https://github.com/abhiTronix/vidgear/wiki/Threaded-Queue-Mode#threaded-queue-mode) which utilizes thread-safe, memory efficient fixed-size [`deques`](https://docs.python.org/3.8/library/collections.html#collections.deque) with approximately the same O(1) performance in either direction. A monitored `deque` always maintains a fixed-length frame buffer in the memory and blocks the thread if the queue is full, or otherwise pops out the frames synchronously and efficiently without any obstructions.

&nbsp;

### 3. How to synchronize between two cameras?
**Answer:** See [this comment](https://github.com/abhiTronix/vidgear/issues/1#issuecomment-473943037)

&nbsp;

### 4. How to set webcam resolution?
**Answer:** See [this comment](https://github.com/abhiTronix/vidgear/pull/4#issuecomment-476534659)

&nbsp;

### 5. How to add live audio to WriteGear?
**Answer:** See [this Wiki Page](https://github.com/abhiTronix/vidgear/wiki/Working-with-Audio#a-live-audio-input-to-writegear-class)

&nbsp;

### 6. How to use specific Hardware Encoder in WriteGear?
**Answer:** See [this wiki example](https://github.com/abhiTronix/vidgear/wiki/Compression-Mode:-FFmpeg#1-use-hardware-encoders-with-writegear-apicompression-mode)

&nbsp;

### 7. How to play YouTube Live Stream with CamGear?
**Answer:** See [this example](https://github.com/abhiTronix/vidgear/wiki/CamGear#3-camgear-api-with-live-youtube-piplineing-using-video-url) and just replace the URL with yours.

&nbsp;

### 8. How to use Color Manipulation in CamGear?
**Answer:** See [this Wiki Page](https://github.com/abhiTronix/vidgear/wiki/Colorspace-Manipulation#colorspace-manipulation-for-video-source)

&nbsp;

### 9. How to use real-time Video Stabilization?
**Answer:** See [this example](https://github.com/abhiTronix/vidgear/wiki/Real-time-Video-Stabilization#3-real-time-stabilization-with-other-vidgear-multi-threaded-gears)

&nbsp;

### 10. What FFmpeg features are supported by WriteGear?
**Answer:** WriteGear allows us to exploit almost all available parameters(`framerate, bitrate, codecs, format, and size, etc.`) supported by FFmpeg, effortlessly and flexibly. To provide this functionality, WriteGear contains `**output_param` dictionary parameter, [see its usage here](https://github.com/abhiTronix/vidgear/wiki/Compression-Mode:-FFmpeg#output-parameterscompression-mode-only)

Best of all, WriteGear grants the freedom to play with any FFmpeg parameter with its exclusive custom Command function(see this [example wiki](https://github.com/abhiTronix/vidgear/wiki/Custom-FFmpeg-Commands-in-WriteGear-API#custom-ffmpeg-commands-in-writegear-api)), while handling all errors robustly.

If an FFmpeg feature/parameter doesn't work for you then [report an issue](https://github.com/abhiTronix/vidgear/wiki/Reporting-Issue#report-the-issue).

&nbsp;

### 11. How to install OpenCV and FFmpeg correctly? 
**Answer:** 
* **OpenCV:** For OpenCV installation, you can follow these online tutorials for [linux][OpenCV-linux] and [raspberry pi][OpenCV-pi], otherwise, install it via pip:
 ```sh
    pip install opencv-python
 ```

* **FFmpeg:** Follow this [dedicated Wiki Page](https://github.com/abhiTronix/vidgear/wiki/FFmpeg-Installation) for FFmpeg installation.

&nbsp;

### 12. How to receive frames & data from multiple Servers at the same time through NetGear API?

**Answer:** See exclusive [**Multi Server Mode** for NetGear API](https://github.com/abhiTronix/vidgear/wiki/Multi-Server-Mode-for-NetGear-API#multi-server-mode-for-netgear-api).

&nbsp;


### 13. How to use ZeroMQ Security Encryption and Authentication in NetGear API?

**Answer:** See exclusive [**Secure Mode: Authentication & Data Encryption in NetGear API**](https://github.com/abhiTronix/vidgear/wiki/Secure-Mode:-Authentication-&-Data-Encryption-in-NetGear-API).

&nbsp;

### 14. Why NetGear API not working correctly?

**Answer:** To Use NetGear API correctly:

* Follow this [Dedicated NetGear Wiki](https://github.com/abhiTronix/vidgear/wiki/NetGear#netgear-api)
* Checkout [PyZmq Docs](https://zeromq.github.io/pyzmq/)
* Check if settings/parameter at Server end exactly match with settings/parameters at Client(s) end(_except `receive_mode` boolean parameter_) and vice-versa.
* Check if only either of two functions (_i.e. `send()` and `recv()`_) is being accessed at any given instance in your application code, based on mode currently activated. 

If still it doesn't work for you then [report an issue](https://github.com/abhiTronix/vidgear/wiki/Reporting-Issue#report-the-issue).

&nbsp;

### 15. What OS are supported by VidGear?
**Answer:** VidGear tested & **supposed to work on all Linux Distros, Windows, and [MacOS(OSX)](https://github.com/abhiTronix/vidgear/pull/42#issuecomment-516296185) OSes** with [`Python 2.7(supported upto vidgear-v0.1.5) & 3+`](https://github.com/abhiTronix/vidgear/issues/29#issue-465029310) and [`pip`](https://pip.pypa.io/en/stable/installing/) installed and configured correctly.

&nbsp;

### 16. What python version supported by VidGear?
**Answer:** See [readme.md](https://github.com/abhiTronix/vidgear/blob/testing/README.md#supported-python-legacies)

&nbsp;

### 17. Why VidGear APIs not working for me?
**Answer:** This Wiki and the [Readme](https://github.com/abhiTronix/vidgear/blob/testing/README.md) contains a lot of detailed information, please take your time to read the information. There is a heavily detailed [Changelog](https://github.com/abhiTronix/vidgear/blob/testing/changelog.md) and [Release](https://github.com/abhiTronix/vidgear/wiki/NetGear#release) changes.
If still, it doesn't work for you then [report an issue](https://github.com/abhiTronix/vidgear/wiki/Reporting-Issue#report-the-issue).

&nbsp;

### 18. How to contribute to VidGear?
**Answer:** See [contributing.md](https://github.com/abhiTronix/vidgear/blob/testing/contributing.md)

&nbsp;

### 19. How do I report an issue?
**Answer:** See [this Wiki Page](https://github.com/abhiTronix/vidgear/wiki/Reporting-Issue#report-the-issue)

&nbsp;

### 20. How to install VidGear Python Library?
**Answer** See [here in readme.md](https://github.com/abhiTronix/vidgear/tree/testing#installation)

&nbsp;

### 21. Can I use VidGear API in my project commercially?
**Answer:** Yes, **but make sure to follow all the Term and Condition given in the [VidGear License](https://github.com/abhiTronix/vidgear/blob/master/LICENSE)**

&nbsp;

[OpenCV-linux]:https://www.pyimagesearch.com/2018/05/28/ubuntu-18-04-how-to-install-opencv/
[OpenCV-pi]:https://www.pyimagesearch.com/2018/09/26/install-opencv-4-on-your-raspberry-pi/