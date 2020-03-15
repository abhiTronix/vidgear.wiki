
<h1 align="center">
  <img src="https://abhitronix.github.io/img/vidgear/vidgear logo.svg" alt="VidGear Logo" width="50%"/>
</h1>


## What is VidGear?
VidGear is a powerful python Video Processing library built with multi-threaded **Gears**(_a.k.a APIs_) each with a unique set of trailblazing features. These APIs provides a easy-to-use, highly extensible, and multi-threaded wrapper around many underlying state-of-the-art libraries such as *[OpenCV ➶](https://github.com/opencv/opencv), [FFmpeg ➶](https://ffmpeg.org/), [starlette ➶](https://www.starlette.io/), [picamera ➶](https://github.com/waveform80/picamera), [pafy ➶](https://github.com/mps-youtube/pafy), [pyzmq ➶](https://github.com/zeromq/pyzmq) and [python-mss ➶](https://github.com/BoboTiG/python-mss)*. **TL;DR**, *VidGear is an ultrafast, compact, flexible and easy-to-adapt complete Video Processing Python Library.*

&nbsp;

## Why is VidGear a thing?

The original motivation and thinking behind creating this project was to build an ultrafast extensible and bugfree python Video Processing library with experimental features like real-time Video-Stabilization, lossless Video-Encoding, and Multi-Threading, etc. But also keeping it simple at the same time, thereby it must let programmers and software developers to easily integrate and perform complex Video Processing tasks in their existing or new applications, without going through various underlying python library's documentation independently and by using just a few lines of code. [continue ...](Project-Motivation#why-is-vidgear-a-thing)

&nbsp;

## Gears, What are these?
VidGear is built with [ultrafast ➶](https://github.com/abhiTronix/vidgear/wiki/FAQ-&-Troubleshooting#2-vidgear-is-ultrafast-but-how) multi-threaded **Gears** each with some unique function/mechanism. Each **Gear** is designed exclusively to handle/control different device/application specific video streams, network streams, and media encoders. These Gear APIs provides an easy-to-use, highly extensible, and a multi-threaded wrapper around many underlying various python libraries to exploit their features and functions directly while providing robust error-handling. 

**These Gears can be classified as follows:**

**A. VideoCapture Gears:**

  * [**CamGear:**](camgear) _Targets various IP-USB-Cameras/Network-Streams/YouTube-Video-URL._
  * [**PiGear:**](pigear) _Targets various Raspberry Pi Camera Modules._
  * [**ScreenGear:**](screengear) _Enables ultra-fast Screen Casting._    
  * [**VideoGear:**](videogear) _A common API with Video Stabilizer wrapper._  

**B. VideoWriter Gear:**

  * [**WriteGear:**](writegear) _Handles easy Lossless Video Encoding and Compression._

**C. Network Gears:**

  * [**NetGear:**](netgear) _Targets synchronous video frames transferring between interconnecting systems over the network._
  
  * **Asynchronous Network Gears:**

    * [**WebGear:**](webgear) _A powerful asynchronous ASGI Video Server that transfers live video frames to any web browser on the network._ <img src="https://raw.githubusercontent.com/abhiTronix/Imbakup/master/Images/new.gif" />
    * [**NetGear_Async**](NetGear_Async) _an asynchronous video-frame messaging framework built on AsyncIO (**TL;DR** [NetGear:](netgear) on Steroids :fire:)._ <img src="https://raw.githubusercontent.com/abhiTronix/Imbakup/master/Images/new.gif" />

&nbsp;

## Need Help?
* [**FAQ & Troubleshooting**](https://github.com/abhiTronix/vidgear/wiki/FAQ-&-Troubleshooting)
* [**Contribution Guidelines**](https://github.com/abhiTronix/vidgear/blob/testing/contributing.md#contributing-guidlines)
* [**Gitter Community channel**](https://gitter.im/vidgear/community?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge) <img src="https://raw.githubusercontent.com/abhiTronix/Imbakup/master/Images/new.gif" />
* [**Reporting Issue**](reporting-issue)

&nbsp;
