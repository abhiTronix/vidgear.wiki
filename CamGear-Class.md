## CamGear
This class targets any common IP & USB Cameras(including [Raspberry Pi Compatible](https://elinux.org/RPi_USB_Webcams)), Various Video Files Formats and Network Video Streams for obtaining high-speed real-time frames by utilizing OpenCV and multi-threading. 

## Importing:

You can import this class as follows:
```
from vidgear.gears import CamGear
```

## Usage:
You can simply specify the source of the video to be used with [**source**](https://github.com/abhiTronix/vidgear/wiki/CamGear-Class#attributes) attribute. The complete example is as follows:
```
# import libraries
from vidgear.gears import CamGear
import cv2

stream = CamGear(source=0).start() # To open video stream on first index(i.e. 0) device

# infinite loop
while True:
	
	frame = stream.read()
	# read frames

	# check if frame is None
	if frame is None:
		if True break the infinite loop
		break
	
	# do something with frame here
	
	cv2.imshow("Output Frame", frame)
	# Show output window

	key = cv2.waitKey(1) & 0xFF
	# check for 'q' key-press
	if key == ord("q"):
		if 'q' key-pressed break out
		break

cv2.destroyAllWindows()
# close output window

stream.stop()
# safely close video stream.
```

## Attributes:
* **source**: take the source value. Its default value is `0`. This attribute can be used to directly input the path of the video. Valid Inputs are:
   * **Index(*integer*):** Index of the video device. For e.g `0` or `1` as follows:
   ```
   stream = CamGear(source=0).start()
   ```
   * **File_path(*string*):** Path of the video file. For e.g `"/home/foo.mp4"` as follows:
   ```
   stream = CamGear(source='/home/foo.mp4').start()
   ```
   * **Network_Stream_Address(*string*):** Network stream address. For e.g `"rtsp://192.168.240.1:5544/ph"`  as follows:
   ```
   stream = CamGear(source='rtsp://192.168.240.1:5544/ph').start()
   ```


