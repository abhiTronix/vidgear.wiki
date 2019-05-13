# VidGear - Documentation :book: 

## What is VidGear?
**VidGear** is a powerful Python Library with Multi-thread Video Processing Gears (*classes*) to enables High-Speed video frames capture(FPS) and Lossless Video Encoding and Compression functionality across various devices and platforms.
&nbsp; 

## How VidGear Works?

### A. VideoCapture Gears: 🎥  

**VidGear contains separate gears(_classes_) to handle different device-specific Video Streams:**
   * [**CamGear: Targets various IP-Cameras/USB-Cameras/Network-Streams/YouTube-Video-URL**](https://github.com/abhiTronix/vidgear/wiki/CamGear-Class)<img src="https://raw.githubusercontent.com/abhiTronix/Imbakup/master/Images/new.gif" />
   * [**PiGear: Targets various Raspberry Pi Camera Modules**](https://github.com/abhiTronix/vidgear/wiki/PiGear-Class)

   **and a common class to access any of the above class separated by [_`enablePiCamera`_](https://github.com/abhiTronix/vidgear/wiki/VideoGear-Class#attributes-and-parameters-wrench) flag:**
   * [**VideoGear: A Common Class**](https://github.com/abhiTronix/vidgear/wiki/VideoGear-Class)
&nbsp; 

### B. VideoWriter Gear: ✍️ 
**VidGear additionally contains `WriteGear` (*built around [FFmpeg](https://ffmpeg.org/) and [OpenCV's VideoWriter Class](https://docs.opencv.org/3.4.3/dd/d9e/classcv_1_1VideoWriter.html)*) that enables Lossless Video Writing and provide flexible Output Video Compression control:**

  *  [**WriteGear: Handles High-Speed Lossless Video Encoding with Compression capabilities**](https://github.com/abhiTronix/vidgear/wiki/WriteGear-Class)<img src="https://raw.githubusercontent.com/abhiTronix/Imbakup/master/Images/new.gif" />
