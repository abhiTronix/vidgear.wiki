## CamGear
This class targets common PC Webcams, Different Video Files and Network Video Streams for obtaining high-speed real-time frames by utilizing OpenCV and multi-threading. 

## Importing:

You can import this class as follows:
```
from vidgear.gears import CamGear
```

## Usage:
You can simply specify the source of the video to be use with [**source**]() attribute. The complete example is as follows:
```
```

## Attributes:
* **source**: take the source value. Its default value is `0`. This attribute can be used to directly input the path of the video. Valid Inputs are:
   * **Index(*integer*):** Index of the video device. For e.g `0` or `1`
   * **File_path(*string*):** Path of the video file. For e.g `"/home/foo.mp4"`
   * **Network_Stream_Address(*string*):** Network stream address. For e.g `"rtsp://192.168.240.1:5544/ph"`  


