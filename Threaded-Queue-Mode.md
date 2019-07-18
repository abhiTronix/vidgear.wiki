<h1 align="center">
  <img src="https://abhitronix.github.io/img/vidgear/vidgear logo.svg" alt="VidGear Logo" width="50%"/>
</h1>

# Threaded Queue Mode 

**Threaded Queue Mode is provided exclusively for vidgear's VideoCapture Classes(_used with `CamGear`, `ScreenGear` and `VideoGear` common class too_) for high performance, synchronized and error-free frame handling.** This Mode is enabled by default for any input video stream - including Network Streams (_except any Live Hardware Camera Feed/devices_).

### Features:

* Enables Blocking, Sequential and Threaded LIFO Frame Handling.
* It Sequentially adds and releases frames to/from deque and handles the overflow of this queue.
* It utilizes deques that support thread-safe, memory efficient appends and pops from either side of the deque with approximately the same O(1) performance in either direction.
* Requires less RAM at due to buffered frames in the deque.

&nbsp;

---

### :warning: Important:

* **Remember: This feature as of now is available with [`testing`](https://github.com/abhiTronix/vidgear/tree/testing) branch only!**
* **[Direct Colorspace conversion/manipulation](https://github.com/abhiTronix/vidgear/wiki/Colorspace-Manipulation#colorspace-manipulation) may result in delayed/incorrect results, only when this mode is activated**
*  **This mode CANNOT be applied to Live Hardware Camera Feed/Devices.**

---
&nbsp;

## Usage:


### 1. Firstly, Kindly clone and install the `testing` branch as follows:
```sh
git clone git clone https://github.com/abhiTronix/vidgear.git
cd testing
git checkout testing
sudo pip install .
cd
```

&nbsp;

### 2. Manually Disabling/Enabling of Threaded Queue Mode:

To manually alter this mode, CamGear Class now provides **`THREADED_QUEUE_MODE`** user-defined flag. This flag can be easily set to `True`(_to enable_) or unset to `False`(_to disable_) this mode by passing this parameter to [**options]() dict of CamGear class as follows:
```python
options = {'THREADED_QUEUE_MODE': False} #to disable Threaded Queue Mode. Default value is True.
```
  **Note::bulb: This flag does not works for Live Hardware Camera Feed/Devices**

&nbsp;

### 3. Example:
```python
# import libraries
from vidgear.gears import CamGear
import cv2

options = {'THREADED_QUEUE_MODE': False} #change here to enable/disable Threaded Queue Mode. Default value is True.

stream = CamGear(source='test.mp4', **options).start() # To open any valid video file stream/network stream. In this case 'test.mp4' file.

# infinite loop
while True:
	
	frame = stream.read()
	# read frames

	# check if frame is None
	if frame is None:
		#if True break the infinite loop
		break
	
	# do something with frame here
	
	cv2.imshow("Output Frame", frame)
	# Show output window

	key = cv2.waitKey(1) & 0xFF
	# check for 'q' key-press
	if key == ord("q"):
		#if 'q' key-pressed break out
		break

cv2.destroyAllWindows()
# close output window

stream.stop()
# safely close video stream.
```
