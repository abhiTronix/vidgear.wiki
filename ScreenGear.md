<h1 align="center">
  <img src="https://abhitronix.github.io/img/vidgear/vidgear logo.svg" alt="VidGear Logo" width="50%"/>
</h1>

# ScreenGear API 

With ScreenGear, we can easily define an area on the computer screen or an open window to record the live screen frames in real-time at the expense of insignificant latency. To achieve this, ScreenGear provides a high-level multi-threaded wrapper around [**`mss`**](https://github.com/BoboTiG/python-mss) python library API and also supports the flexible direct parameter manipulation. Furthermore, ScreenGear relies on [**Threaded Queue mode**](https://github.com/abhiTronix/vidgear/wiki/Threaded-Queue-Mode) for ultra-fast live frame handling and which is enabled by default.

---

### Important: :warning:  

* **Remember: This feature/Class as of now is available with [`testing`](https://github.com/abhiTronix/vidgear/tree/testing) branch only!**

* **Python-mss dropped support for legacy `Python 2.7` in the latest release** _(Related [PR](https://github.com/BoboTiG/python-mss/pull/99#issue-248984666)_). Therefore latest Python-mss/ScreenGear may not work with python 2.7 builds, but you can surely try older versions of mss instead at your own risk!

---

&nbsp; 

## Importing:

You can easily import ScreenGear as follows:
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

**Below is a snapshot of a ScreenGear API in action:**

<p align="center">
  <img src="https://github.com/abhiTronix/Imbakup/raw/master/Images/screengear.gif" alt="ScreenGear in action!" />
</p>

Code to generate the above result:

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
&nbsp; 

### 2. ScreenGear with flexible parameter control:
ScreenGear contains certain [parameters](#parameters-and-attributes-wrench) which allow us to directly control/set the input dimensions of screen and monitor to grab screen from. In addition to this, a _special parameter such as [`THREADED_QUEUE_MODE`](https://github.com/abhiTronix/vidgear/wiki/Threaded-Queue-Mode#2-manually-disablingenabling-of-threaded-queue-mode) is also supported._ Here's an example:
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
&nbsp; 

### 3. ScreenGear with WriteGear API:
ScreenGear can be used with WriteGear directly without any compatibility issues as follows:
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
1. **`monitor`**(_int_): sets the index of the monitor where to grab a frame from. More information can be found [here](https://python-mss.readthedocs.io/api.html#mss.tools.mss.base.MSSMixin.monitors). Its default value is `1` (*means the current monitor will be used*).

   **:warning: `monitor` value cannot be negative, Otherwise it will throw ValueError**

2. **`colorspace`**(_string_): set the colorspace of the video stream. Its default value is `None`. **Check out its detailed Usage [here](https://github.com/abhiTronix/vidgear/wiki/Colorspace-Manipulation#colorspace-manipulation)**

3. **`**options`**(_dict_): can be used to pass tweaked parameters to ScreenGear API. This dictionary parameter provides us flexibility to directly set the dimensions of the given monitor's region which is going to be casted(More information can be found [here](https://python-mss.readthedocs.io/api.html#mss.tools.mss.base.MSSMixin.monitors)) and also supports various special parameter to tweak internal properties of ScreenGear. All these parameters can be passed using `**option` attribute as follows*:
   ```python
   options = {'top': 40, 'left': 0, 'width': 100, 'height': 100} # define dimensions of screen w.r.t to given monitor to be captured
   ```
   * Currently supported valid parameters  for a given monitor(*default is 1*) are as follows: 
     * **left:** the x-coordinate of the upper-left corner of the region
     * **top:** the y-coordinate of the upper-left corner of the region
     * **width:** the width of the region
     * **height:** the height of the region
     * :bulb: Special parameter such as [`THREADED_QUEUE_MODE`](https://github.com/abhiTronix/vidgear/wiki/Threaded-Queue-Mode#2-manually-disablingenabling-of-threaded-queue-mode) is also supported.

4. **`logging`**(_boolean_): set this flag to `enable/disable` error logging essential for debugging. Its default value is `False`.