
<h1 align="center">
  <img src="https://abhitronix.github.io/img/vidgear/vidgear logo.svg" alt="VidGear Logo" width="50%"/>
</h1>


## What is VidGear?

> **TL;DR**, *VidGear is an ultrafast, compact, flexible and easy-to-adapt complete Video Processing Python Library.*

VidGear is a powerful python Video Processing library built with multiple APIs *(a.k.a [**Gears**](#gears))* each with a unique set of trailblazing features. These APIs provides an easy-to-use, highly extensible, multi-threaded & asyncio wrapper around many underlying state-of-the-art libraries such as  *[OpenCV ➶](https://github.com/opencv/opencv), [FFmpeg ➶](https://ffmpeg.org/), [starlette ➶](https://www.starlette.io/), [picamera ➶](https://github.com/waveform80/picamera), [pafy ➶](https://github.com/mps-youtube/pafy), [pyzmq ➶](https://github.com/zeromq/pyzmq) and [python-mss ➶](https://github.com/BoboTiG/python-mss)*


&nbsp;

## Why is VidGear a thing?

The original motivation and thinking behind creating this project was to build an ultrafast extensible and bug-free python Video Processing library with experimental features like real-time Video-Stabilization, lossless Video-Encoding, and Multi-Threading, etc. But also keeping it simple at the same time, thereby it must let programmers and software developers to easily integrate and perform complex Video Processing tasks in their existing or new applications, without going through various underlying python library's documentation independently and by using just a few lines of code. [continue ...](Project-Motivation#why-is-vidgear-a-thing)

&nbsp;

## Gears, What are these?

> **VidGear is built with multiple APIs *(a.k.a Gears)*, each with some unique function/mechanism.**

Each of these APIs is exclusively designed to handle/control different device-specific video streams, network streams, and media encoders. These APIs provide an easy-to-use, highly extensible, multi-threaded and asyncio wrapper around state-of-the-art libraries under the hood to exploit their internal parameters and methods flexibly while providing robust error-handling and unparalleled performance.

**These Gears can be classified as follows:**

**A. VideoCapture Gears:**

  * [**CamGear:**](camgear) _Targets various IP-USB-Cameras/Network-Streams/YouTube-Video-URL._
  * [**PiGear:**](pigear) _Targets various Raspberry Pi Camera Modules._
  * [**ScreenGear:**](screengear) _Enables ultra-fast Screen Casting._    
  * [**VideoGear:**](videogear) _A common API with Video Stabilizer wrapper._  

**B. VideoWriter Gear:**

  * [**WriteGear:**](writegear) _Handles easy Lossless Video Encoding and Compression._

**C. Network Gears:**

  * [**NetGear:**](netgear) _Targets flexible video-frames and data transfer between interconnecting systems over the network._
  
  * **Asynchronous I/O Network Gears:**

    * [**WebGear:**](webgear) _ASGI Video Server that transfers live video frames to any web browser on the network._ <img src="https://raw.githubusercontent.com/abhiTronix/Imbakup/master/Images/new.gif" />
    * [**NetGear_Async**](NetGear_Async) _Fast, Memory-Efficient Asyncio video-frame messaging framework._ <img src="https://raw.githubusercontent.com/abhiTronix/Imbakup/master/Images/new.gif" />

&nbsp;

## Need Help?

* [**FAQ & Troubleshooting**](https://github.com/abhiTronix/vidgear/wiki/FAQ-&-Troubleshooting) _(Recommended)_ <img src="https://raw.githubusercontent.com/abhiTronix/Imbakup/master/Images/new.gif" />
* [**Contribution Guidelines**](https://github.com/abhiTronix/vidgear/blob/testing/contributing.md#contributing-guidlines)
* [**Gitter Community channel**](https://gitter.im/vidgear/community?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge) <img src="https://raw.githubusercontent.com/abhiTronix/Imbakup/master/Images/new.gif" />
* [**Reporting an Issue**](https://github.com/abhiTronix/vidgear/blob/testing/contributing.md#reporting-an-issue)

&nbsp;
