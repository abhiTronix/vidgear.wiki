## CamGear
This class targets _any common IP or USB Cameras(including [Raspberry Pi Compatible](https://elinux.org/RPi_USB_Webcams)), Various Video Files Formats and Network Video Streams(Including [Gstreamer Raw Video Capture Pipeline](https://gstreamer.freedesktop.org/documentation/frequently-asked-questions/using.html))_ for obtaining high-speed real-time frames by utilizing OpenCV and multi-threading. 

## Importing:

You can import this class as follows:
```python
from vidgear.gears import CamGear
```

## Usage:
You can simply specify the source of the video to be used with [**source**](https://github.com/abhiTronix/vidgear/wiki/CamGear-Class#attributes) attribute. The complete example is as follows:
```python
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
   * **Index(*integer*):** Valid index of the video device. For e.g `0` or `1` as follows:
   ```python
   stream = CamGear(source=0).start()
   ```
   * **File_path(*string*):** Valid path of the video file. For e.g `"/home/foo.mp4"` as follows:
   ```python
   stream = CamGear(source='/home/foo.mp4').start()
   ```
   * **Network_Stream_Address(*string*):** Incoming Stream Valid Network address. For e.g `'rtsp://192.168.31.163:554/'`as follows:

   ```python
   stream = CamGear(source='rtsp://192.168.31.163:554/').start()
   ```

   *  **GStreamer Support:** CamGear Class also supports GStreamer Pipeline. Note ***that needs your OpenCV to have been built with GStreamer support***, you can check this as follows:

     
      `print(cv2.getBuildInformation())` and check output if contains something similar as follows:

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