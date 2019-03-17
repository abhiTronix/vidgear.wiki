# VidGear

VidGear is a small python wrapper around OpenCV [Video I/O module](https://docs.opencv.org/master/d0/da7/videoio_overview.html) that contains powerful multi-thread modules(gears) to enable high-speed frame-read functionality across various devices and platforms.

## VidGear Gears(Classes) with example:

VidGear contains separate classes(gears) to handle different device-specific Video Streams:

- [**CamGear**]()
- [**PiGear**]()

and a common class to access any of the above class separated by 'enablePiCamera' flag:

- [**VideoGear**]()
