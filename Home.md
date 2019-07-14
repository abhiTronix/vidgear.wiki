# VidGear [v0.1.5] - Docs :book:
&nbsp;  

## What is VidGear?
_`VidGear` is a powerful Python Library with Multi-thread Video Processing Gears (*classes*) which are power packed with unique trailblazing features. VidGear provides a complete high-level easy-to-use multi-threaded wrapper on top of OpenCV, PiCamera, FFmpeg and Python-mss like state-of-the-art python libraries and enables extended flexibility with full control over any parameters/properties of these libraries in few lines of code. **It's a simple, hyperfast, flexible,  scalable and well-documented complete solution for performance-oriented video processing.**_

&nbsp; 

## How VidGear actually Works?

###  A. VideoCapture Gears: :movie_camera: 

* **VidGear contains separate multi-threaded gears(_classes_) for handling various device-specific Video Streams such as:**
   * **[CamGear:](https://github.com/abhiTronix/vidgear/wiki/CamGear-Class) Targets various IP-USB-Cameras/Network-Streams/YouTube-Video-URL**
   * **[PiGear:](https://github.com/abhiTronix/vidgear/wiki/PiGear-Class) Targets various Raspberry Pi Camera Modules**
   * **[ScreenGear:](https://github.com/abhiTronix/vidgear/wiki/ScreenGear-Class) A high-level multi-threaded wrapper that enables ultra-fast Screen Casting** <img src="https://raw.githubusercontent.com/abhiTronix/Imbakup/master/Images/new.gif" />

* **and a common gear that provides an internal wrapper around vidgear's high-performance real-time Video [Stabilizer class](https://github.com/abhiTronix/vidgear/wiki/Stabilizer-Class):**
   * **[VideoGear:](https://github.com/abhiTronix/vidgear/wiki/VideoGear-Class) A common class with real-time Video Stabilizer wrapper** <img src="https://raw.githubusercontent.com/abhiTronix/Imbakup/master/Images/new.gif" />
&nbsp; 

###  B. VideoWriter Gear: :pen: 

* **VidGear forbye contains `WriteGear`class that enables flexible & lossless Video encoding & writing:**

  *  **[WriteGear:](https://github.com/abhiTronix/vidgear/wiki/WriteGear-Class) Handles High-Speed Lossless Video Encoding with Compression capabilities** <img src="https://raw.githubusercontent.com/abhiTronix/Imbakup/master/Images/new.gif" />
###  C. Network Gear: :spider_web: 

* **For transferring frames over the network, VidGear employes a high-level multi-threaded performance wrapper around [ZMQ](http://zeromq.org/) messaging library:**

  *  **[NetGear:](https://github.com/abhiTronix/vidgear/wiki/NetGear-Class) real-time synchronous video frames transferring between interconnecting systems over the network** <img src="https://raw.githubusercontent.com/abhiTronix/Imbakup/master/Images/new.gif" />

&nbsp; 

## Something isn't working in vidgear? :frowning_face: 

* **No worries, raise an issue [here](https://github.com/abhiTronix/vidgear/issues) and we will work together on it.**

&nbsp; 

## How can I contribute to the development of VidGear? :handshake: 
* **You are welcome to contribute with new [pull requests](https://github.com/abhiTronix/vidgear/pulls).**
* **Or, you can suggest any new features/enhancements/device-support that you want to see in next release simply by commenting in the comment section [here](https://github.com/abhiTronix/vidgear/pull/17#issue-282295517)**

&nbsp; 

