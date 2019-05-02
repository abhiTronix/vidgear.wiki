# VidGear - Documentation :book: 

***contains powerful [Multi-thread Video Processing Gears](https://github.com/abhiTronix/vidgear#gears) (*classes*) to enables High-Speed video frames capture(FPS) and Lossless Video Encoding and Compression functionality across various devices and platforms.***

&nbsp; 

## VideoCapture Gears:

**`VidGear` contains separate classes(gears) to handle different device-specific VideoCapture Streams:**

   ◼️ [**CamGear: Targetting IP-Cameras/USB-Cameras/Network-Streams/YouTube-Video-URL**](https://github.com/abhiTronix/vidgear/wiki/CamGear-Class)<img src="https://raw.githubusercontent.com/abhiTronix/Imbakup/master/Images/new.gif" />
     
   ◼️  [**PiGear: Targetting Raspberry Pi Camera Modules**](https://github.com/abhiTronix/vidgear/wiki/PiGear-Class)

   **and a common class to access any of the above class separated by `enablePiCamera` flag:**

  💱 [**VideoGear: Common Class**](https://github.com/abhiTronix/vidgear/wiki/VideoGear-Class)

&nbsp; 

## VideoWriter Gear:
**`VidGear` additionally contains `WriteGear` class (*built around [FFmpeg](https://ffmpeg.org/) and [OpenCV's VideoWriter Class](https://docs.opencv.org/3.4.3/dd/d9e/classcv_1_1VideoWriter.html)*) that enables *Lossless Video Writing and provide flexible Output Video Compression control*.**

  ◼️  [**WriteGear: Enables High-Speed Lossless Video Encoding with Compression capabilities**](https://github.com/abhiTronix/vidgear/wiki/WriteGear-Class)<img src="https://raw.githubusercontent.com/abhiTronix/Imbakup/master/Images/new.gif" />
