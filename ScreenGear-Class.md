# ScreenGear :gear: 

**This Class provides a high-level multi-threaded wrapper around [Python-mss](https://github.com/BoboTiG/python-mss) library** which enables us to easily define an area on the computer screen or an open window to record the live screen high-speed frames and thereby pipeline those frames for further processing at expense merely any latency all under a single class. Furthermore, this Class also supports direct mss parameter manipulations given us flexible control over the input. Furthermore, this class relies on [**Threaded Queue mode**](https://github.com/abhiTronix/vidgear/wiki/Threaded-Queue-Mode) for ultra-fast live frame handling and which is enabled by default.

---

### Important: :warning:  

* **Remember: This feature/Class as of now is available with [`testing`](https://github.com/abhiTronix/vidgear/tree/testing) branch only!**

* **Python-mss dropped support for legacy `Python 2.7` in the latest release** _(Related [PR](https://github.com/BoboTiG/python-mss/pull/99#issue-248984666)_). Therefore latest Python-mss/ScreenGear may not work with python 2.7 builds, but you can surely try older versions of mss instead at your own risk!

---

&nbsp; 

## Importing:

You can easily import this class into your python project as follows:
```python
from vidgear.gears import ScreenGear
```

&nbsp; 

## Usage: :hammer: 

### Firstly, Kindly clone and install the `testing` branch as follows:

```sh
git clone git clone https://github.com/abhiTronix/vidgear.git
cd testing
git checkout testing
sudo pip install .
cd
```

### 1. Basic Usage:
```python
# import libraries
from vidgear.gears import ScreenGear
import cv2

stream = ScreenGear().start()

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

### 2. ScreenGear with flexible parameter control:
ScreenGear contains certain [parameter/attributes]() which allow us to directly control/set the input dimensions of screen and monitor to grab screen from etc. _Also special parameter such as [`THREADED_QUEUE_MODE`](https://github.com/abhiTronix/vidgear/wiki/Threaded-Queue-Mode#2-manually-disablingenabling-of-threaded-queue-mode) is also supported._ Here's an example:
```python
# import libraries
from vidgear.gears import ScreenGear
import cv2


options = {'top': 40, 'left': 0, 'width': 100, 'height': 100} # define dimensions of screen w.r.t to given monitor to be captured
stream = ScreenGear(monitor=1, logging=True, **options).start() #Open Live Screencast on current monitor 

# infinite loop
while True:
	
	frame = stream.read()
	# read frames

	# check if frame is None
	if frame is None:
		#if True break the infinite loop
		break
	

	# {do something with frame here}
       
        # Show output window
	cv2.imshow("Output Frame", frame)

	key = cv2.waitKey(1) & 0xFF
	# check for 'q' key-press
	if key == ord("q"):
		#if 'q' key-pressed break out
		break

cv2.destroyAllWindows()
# close output window

stream.stop()
# safely close video stream
``` 

### 3. ScreenGear with VidGear's Writer Class:
ScreenGear can be used with vidgear's writer class(i.e WriteGear) directly without any compatibility issues as follows:
```python
# import libraries
from vidgear.gears import ScreenGear
from vidgear.gears import WriteGear
import cv2


options = {'top': 40, 'left': 0, 'width': 100, 'height': 100} # define dimensions of screen w.r.t to given monitor to be captured

output_params = {"-vcodec":"libx264", "-crf": 0, "-preset": "fast"} #define (Codec,CRF,preset) FFmpeg tweak parameters for writer


stream = ScreenGear(monitor=1, logging=True, **options).start() #Open Live Screencast on current monitor 

writer = WriteGear(output_filename = 'Output.mp4', compression_mode = True, logging = True, **output_params) #Define writer with output filename 'Output.mp4' 

# infinite loop
while True:
	
	frame = stream.read()
	# read frames

	# check if frame is None
	if frame is None:
		#if True break the infinite loop
		break
	

	# {do something with frame here}
        gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)

	# write a modified frame to writer
        writer.write(gray) 
       
        # Show output window
	cv2.imshow("Output Frame", frame)

	key = cv2.waitKey(1) & 0xFF
	# check for 'q' key-press
	if key == ord("q"):
		#if 'q' key-pressed break out
		break

cv2.destroyAllWindows()
# close output window

stream.stop()
# safely close video stream
writer.close()
# safely close writer
``` 


&nbsp; 

## Parameters and Attributes: :wrench: 
1. **`monitor`**(int): sets the Positions/Location of monitor where to grab frame from. More information can be found [here](https://python-mss.readthedocs.io/api.html#mss.tools.mss.base.MSSMixin.monitors). It default value is `1` (*means current monitor will be used*).

2. **`colorspace`**(string): set the colorspace of the video stream. Its default value is `None`. **Check out its detailed Usage [here](https://github.com/abhiTronix/vidgear/wiki/Colorspace-Manipulation#colorspace-manipulation)**

3. **`**options`**(dict): can be used to pass parameters to ScreenGear Class. This attribute provides the flexibility to manipulate mss input parameters directly like the dimensions of the region of the given monitor from where the frames to be grabbed. More information can be found [here](https://python-mss.readthedocs.io/api.html#mss.tools.mss.base.MSSMixin.monitors). These parameters can be passed using `**option` attribute, *allows you to pass the keyworded variable length of arguments to ScreenGear Class as follows*:
   ```python
   options = {'top': 40, 'left': 0, 'width': 100, 'height': 100} # define dimensions of screen w.r.t to given monitor to be captured
   ```
   * Currently supported valid parameters  for a given monitor(*default is 1*) are as follows: 
     * **left:** the x-coordinate of the upper-left corner of the region
     * **top:** the y-coordinate of the upper-left corner of the region
     * **width:** the width of the region
     * **height:** the height of the region
     * :bulb: Special parameter such as [`THREADED_QUEUE_MODE`](https://github.com/abhiTronix/vidgear/wiki/Threaded-Queue-Mode#2-manually-disablingenabling-of-threaded-queue-mode) is also supported.

4. **`logging`**(boolean): set this flag to `enable/disable` error logging essential for debugging. Its default value is `False`.