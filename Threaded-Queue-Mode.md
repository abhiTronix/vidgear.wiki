<h1 align="center">
  <img src="https://abhitronix.github.io/img/vidgear/vidgear logo.svg" alt="VidGear Logo" width="50%"/>
</h1>

# Threaded Queue Mode 

Threaded Queue Mode is designed exclusively for some VidGear APIs(_i.e CamGear, ScreenGear, VideoGear, and NetGear(Client's end) too_) for high performance, synchronized and error-free frame handling. This Mode is enabled by default for any input video stream - including Network Streams (_except any realtime Camera Feed/devices_).

### Features:

* Enables Blocking, Sequential and Threaded LIFO Frame Handling.
* It Sequentially adds and releases frames to/from deque and handles the overflow of this queue.
* It utilizes deques that support thread-safe, memory efficient appends and pops from either side of the deque with approximately the same O(1) performance in either direction.
* Requires less RAM at due to buffered frames in the deque.

&nbsp;

---

### Important::warning:

*  *[**Direct Colorspace conversion**](https://github.com/abhiTronix/vidgear/wiki/Colorspace-Manipulation#there-are-two-ways-to-alter-colorspace) may result in delayed results, only when this mode is activated*
*  *This mode **CANNOT** be applied to Live Hardware Camera Feed/Devices.*

---
&nbsp;

## Parameters Supported:

### 1. Manually Disabling/Enabling of Threaded Queue Mode:

Threaded Queue Mode is enabled by default for any input video stream - including Network Streams (_except any Camera Feed/devices_). 

To manually alter this mode, VidGear now provides **`THREADED_QUEUE_MODE`** user-defined attribute. But using this attribute one can easily override it to `False`(_to disable_) or back to `True`(_to enable_) this mode by passing this parameter to [**options]() dict of the given API as follows:
```python
options = {'THREADED_QUEUE_MODE': False} #to disable Threaded Queue Mode. 
```
#### Important::warning: 
* **This flag is NOT supported by ScreenGear & NetGear APIs as Threaded Queue Mode is essential for their core operations.**
* **This flag DOES NOT work with Live Hardware Camera Feed/Devices**

&nbsp;

### 2. Usage Example:

---
**:warning: Disabling Threaded Queue Mode may result in various undesired behaviors such as _Non-Blocking frame handling, frame-skipping, etc._ Therefore, _:warning: Use it at Your Own Risk!_ More Insight can be found [here](https://github.com/abhiTronix/vidgear/issues/20#issue-452339596)**

---

```python
# import libraries
from vidgear.gears import CamGear
import cv2

options = {'THREADED_QUEUE_MODE': False} #change here to enable/disable Threaded Queue Mode. Default value is `True`.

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
