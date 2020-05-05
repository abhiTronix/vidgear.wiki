<h1 align="center">
  <img src="https://abhitronix.github.io/img/vidgear/vidgear logo.svg" alt="VidGear Logo" width="50%"/>
</h1>

# ScreenGear API 

> *ScreenGear API act as Screen Recorder, that can grab frames from your monitor in real-time either by define an area on the computer screen or fullscreen at the expense of insignificant latency. It also provide seamless support for capturing frames from multiple monitors.*

<p align="center">
  <img src="https://github.com/abhiTronix/Imbakup/raw/master/Images/screengear.gif" alt="ScreenGear in action!" />
  <br>
  <sub><i>snapshot of a ScreenGear API in action</i></sub>
</p>


With ScreenGear, we can easily define an area on the computer screen or an open window to record the live screen frames in real-time at the expense of insignificant latency. To achieve this, ScreenGear provides a high-level multi-threaded wrapper around [**`mss`**](https://github.com/BoboTiG/python-mss) python library API and also supports the flexible direct parameter manipulation. Furthermore, ScreenGear relies on [**Threaded Queue mode**](https://github.com/abhiTronix/vidgear/wiki/Threaded-Queue-Mode) for ultra-fast live frame handling by default.

&nbsp; 

---
### Important :bulb:  

* *It is advised to enable logging (`logging = True`) on the first run, to easily identify any runtime errors.*
---

&nbsp;

&nbsp;


### Table of Contents:

* [**Importing**](#importing)
* [**Usage**](#usage-hammer)
  * [Bare-Minimum Example](#1-bare-minimum-example)
  * [ScreenGear with flexible parameters control](#2-screengear-with-flexible-parameters-control)
  * [ScreenGear with WriteGear API](#3-screengear-with-writegear-api)
* [**Parameters and Attributes**](#parameters-and-attributes-wrench)

&nbsp; 

&nbsp; 

## Importing:

You can easily import ScreenGear as follows:

```python
from vidgear.gears import ScreenGear
```

&nbsp; 

## Usage: :hammer: 

### 1. Bare-Minimum Example:

```python
# import required libraries
from vidgear.gears import ScreenGear
import cv2

# open video stream with default parameters
stream = ScreenGear().start()

# loop over
while True:

    # read frames from stream
    frame = stream.read()

    # check for frame if Nonetype
    if frame is None:
        break


    # {do something with the frame here}


    # Show output window
    cv2.imshow("Output Frame", frame)

    # check for 'q' key if pressed
    key = cv2.waitKey(1) & 0xFF
    if key == ord("q"):
        break

# close output window
cv2.destroyAllWindows()

# safely close video stream
stream.stop()
```
&nbsp; 

### 2. ScreenGear with flexible parameters control:

> ScreenGear provides [`**options`](#parameters-and-attributes-wrench) parameter, which provides us the flexibility to directly control/set the input dimensions of screen w.r.t selected `monitor` value.

The suitable example is as follows:

```python
# import required libraries
from vidgear.gears import ScreenGear
import cv2

# define dimensions of screen w.r.t to given monitor to be captured
options = {'top': 40, 'left': 0, 'width': 100, 'height': 100}

# open video stream with defined parameters
stream = ScreenGear(monitor=1, logging=True, **options).start()

# loop over
while True:

    # read frames from stream
    frame = stream.read()

    # check for frame if Nonetype
    if frame is None:
        break


    # {do something with the frame here}


    # Show output window
    cv2.imshow("Output Frame", frame)

    # check for 'q' key if pressed
    key = cv2.waitKey(1) & 0xFF
    if key == ord("q"):
        break

# close output window
cv2.destroyAllWindows()

# safely close video stream
stream.stop()
``` 
&nbsp; 

### 3. ScreenGear with WriteGear API:

> ScreenGear can be used in conjunction with WriteGear API directly without any compatibility issues. 

The suitable example is as follows:

```python
# import required libraries
from vidgear.gears import ScreenGear
from vidgear.gears import WriteGear
import cv2


# define dimensions of screen w.r.t to given monitor to be captured
options = {'top': 40, 'left': 0, 'width': 100, 'height': 100}

# define suitable (Codec,CRF,preset) FFmpeg parameters for writer
output_params = {"-vcodec":"libx264", "-crf": 0, "-preset": "fast"}

# open video stream with defined parameters
stream = ScreenGear(monitor=1, logging=True, **options).start()

# Define writer with defined parameters and suitable output filename for e.g. `Output.mp4`
writer = WriteGear(output_filename = 'Output.mp4', logging = True, **output_params)

# loop over
while True:

    # read frames from stream
    frame = stream.read()

    # check for frame if Nonetype
    if frame is None:
        break


    # {do something with the frame here}
    # lets convert frame to gray for this example
    gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)

    # write gray frame to writer
    writer.write(gray)

    # Show output window
    cv2.imshow("Output Gray Frame", gray)

    # check for 'q' key if pressed
    key = cv2.waitKey(1) & 0xFF
    if key == ord("q"):
        break

# close output window
cv2.destroyAllWindows()

# safely close video stream
stream.stop()

# safely close writer
writer.close()
``` 

&nbsp; 

&nbsp; 


## Parameters and Attributes: :wrench:

* **`monitor`** (_int_) : sets the index of the monitor screen, where to grab live frames from. More information can be found [here ➶](https://python-mss.readthedocs.io/api.html#mss.tools.mss.base.MSSMixin.monitors). You set its value to `0` to fetch frames from all connected monitor screens. Its default value is `1` (*means the current monitor will be used*).

  **:warning: `monitor` value cannot be negative, Otherwise, it will throw `ValueError`!**

* **`colorspace`** (_string_) : set the colorspace of the source stream. Its default value is `None`. **Check out its detailed Usage [here ➶](https://github.com/abhiTronix/vidgear/wiki/Colorspace-Manipulation#colorspace-manipulation)**.

* **`**options`** (_dict_) : provides us the flexibility to directly control/set the input dimensions of screen w.r.t selected `monitor` value. (More information can be found [here ➶](https://python-mss.readthedocs.io/api.html#mss.tools.mss.base.MSSMixin.monitors)). Currently supported valid parameters  for selected `monitor` _(default is `1`)_ are as follows: 
  
  * **left:** the x-coordinate of the upper-left corner of the region
  * **top:** the y-coordinate of the upper-left corner of the region
  * **width:** the width of the region
  * **height:** the height of the region

  These parameters can be passed using `**option` attribute as follows:

  ```python
  options = {'top': 40, 'left': 0, 'width': 100, 'height': 100} # defines dimensions of screen w.r.t given monitor to be captured
  ```

* **`logging`** (_boolean_) : set this flag to `enable/disable` logging, essential for debugging. Its default value is `False`.

&nbsp; 
