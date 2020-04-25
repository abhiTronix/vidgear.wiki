<h1 align="center">
  <img src="https://abhitronix.github.io/img/vidgear/vidgear logo.svg" alt="VidGear Logo" width="50%"/>
</h1>

# Threaded Queue Mode 

Threaded Queue Mode is designed exclusively for VidGear for its Videocapture and Network APIs(_i.e CamGear, ScreenGear, VideoGear, and NetGear(Client's end)_) for high-performance, synchronized and error-free frame handling with Multi-Threading. 

This Mode is enabled by default for any input video stream - including Network Streams except any real-time Camera Feed/devices.

&nbsp;

### What's the importance of Threaded Queue Mode ?

VidGear's videocapture APIs in layman's words employs python [**Multi-threading ➶**](https://docs.python.org/3/library/threading.html) to separate various tasks(such as encoding, decoding) to multiple independent threads. These threads executes different video processing operations at the same time in the background([daemon ➶](https://en.wikipedia.org/wiki/Daemon_(computing))) by overlapping the waiting times. In this way, VidGear APIs keeps on processing frames faster in background regardless of how sluggish is the main python thread in our python application is. But, this approach may have a downside too and may result in undesired effects like frame-skipping, race-condition, etc., _Therefore to prevent these problems, we introduced exclusive **Thread-Queue-Mode** for VidGear, which utilizes thread-safe, memory efficient fixed-size [**deques ➶**](https://docs.python.org/3.8/library/collections.html#collections.deque) with approximately the same O(1) performance in either direction. This monitored `deque` always maintains a fixed-length frame buffer in the memory and blocks the thread if the queue is full, or otherwise pops out the frames synchronously and efficiently without any obstructions._

&nbsp;

### Features:

* _Enables Blocking, Sequential and Threaded LIFO Frame Handling._

* _It Sequentially adds and releases frames to/from `deque` and handles the overflow of this queue._

* _It utilizes `deques` that support thread-safe, memory efficient appends and pops from either side with approximately the same O(1) performance in either direction._

* _Requires less RAM at due to buffered frames in the `deque`._

&nbsp;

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
