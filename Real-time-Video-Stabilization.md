<h1 align="center">
  <img src="https://abhitronix.github.io/img/vidgear/vidgear logo.svg" alt="VidGear Logo" width="50%"/>
</h1>

# Real-time Video Stabilization
VidGear now provides real-time Video Stabilization with minimalistic latency and at the expense of little to no additional computational power requirement with [Stabilizer Class](https://github.com/abhiTronix/vidgear/wiki/Stabilizer-Class). The basic idea behind it is to tracks and save the salient feature array for the given number of frames and then uses these anchor point to cancel out all perturbations relative to it for the incoming frames in the queue. This class relies heavily on Threaded Queue mode for error-free, ultrafast frame handling and it is enabled by default. This stabilization feature in VideoGear can be activated with [`stabilize`](https://github.com/abhiTronix/vidgear/wiki/VideoGear-Class#attributes-and-parameters-wrench) boolean flag during initialization.

### Features :
- Real-time stabilization with low latency and no extra resources.
- Works exceptionally well with low-frequency jitter.
- Integrated with `VideoGear` API therefore can be applied to any incoming stream.
- Also works standalone.

&nbsp;

---

### :warning: Important:

* **Remember: This feature as of now is available with [`testing`](https://github.com/abhiTronix/vidgear/tree/testing) branch only!**
* :warning: **The stabilizer may not perform well against High-frequency jitter in video. Use at your own risk!** :warning:

---
&nbsp;

## Usage:

### Firstly, Kindly clone and install the `testing` branch as follows:

```sh
git clone git clone https://github.com/abhiTronix/vidgear.git
cd testing
git checkout testing
sudo pip install .
cd
```

&nbsp;

### 1. Using VideoGear Class with stabilization activated: (Recommended)

* [**See Complete Usage Example Here ➶**](https://github.com/abhiTronix/vidgear/wiki/VideoGear#2-using-real-time-video-stabilizer-)


&nbsp;

### 2. Using Stabilizer Class Directly with OpenCV:

The VidGear's stabilizer class can also work standalone easily with any Computer Vision library such as OpenCV as follows:

---

**Note: :bulb: [`Stabilizer Class`](https://github.com/abhiTronix/vidgear/wiki/Stabilizer-Class) Class provide access to the certain parameter which is as follows:**

- **smoothing_radius:**(_int_) to alter averaging window size. It handles the quality of stabilization at the expense of latency and sudden panning. Larger its value, less will be panning, more will be latency and vice-versa. Its default value is `25`.
- **border_size:** (_int_) to alter output border cropping. It's will crop the border to reduce the black borders from stabilization being too noticeable. Larger its value more will be cropping. Its default value is `0` (i.e. no cropping).			
- **border_type:**(_string_) to change the border mode. Valid border types are `'black'`, `'reflect'`, `'reflect_101'`, `'replicate'` and `'wrap'`. Its default value is `'black'`
- **logging:**(_boolean_) set this flag to enable/disable error logging essential for debugging. Its default value is `False`.

---

```python
from vidgear.gears.stabilizer import Stabilizer
import cv2

stream = cv2.VideoCapture(0) #Open any video stream such as live webcam video stream on first index(i.e. 0) device

stab = Stabilizer() #initiate stabilizer object with default parameters

# infinite loop
while True:
	
	# read frames
	(grabbed, frame) = stream.read()

	# check if frame empty
	if not grabbed:
		#if True break the infinite loop
		break
		
	#send current frame to stabilizer for processing
	stabilized_frame = stab.stabilize(frame)
		
	#hack for stabilizer which is still initializing
	if stabilized_frame is None:
		#wait till initialization is not completed
		continue 

	#do something with stabilized frame here
	   
	# Show output window
	cv2.imshow("Stabilized Frame", stabilized_frame)

	key = cv2.waitKey(1) & 0xFF
	# check for 'q' key-press
	if key == ord("q"):
		#if 'q' key-pressed break out
		break

cv2.destroyAllWindows()
# close output window

stream.release()
# safely close video stream

```
&nbsp;

### 3. Using Stabilizer Class with VidGear Multi-Threaded Classes:
You can also easily use the [Stabilizer class](https://github.com/abhiTronix/vidgear/wiki/Stabilizer-Class) with Vidgear's various Multi-Threaded Classes without any extra effort as follows: 

```python
# import libraries
from vidgear.gears import CamGear
from vidgear.gears import WriteGear
from vidgear.gears.stabilizer import Stabilizer

import cv2

stream = CamGear(source='test.mp4').start() # To open any valid video stream 

writer = WriteGear(output_filename = 'Output.mp4') #Define writer

stab = Stabilizer() #initiate stabilizer object

# infinite loop
while True:
	
	frame = stream.read()
	# read stabilized frames

	# check if frame is None
	if frame is None:
		#if True break the infinite loop
		break

        #send current frame to stabilizer for processing
	stabilized_frame = stab.stabilize(frame)
		
	#hack for stabilizer which is still initializing
	if stabilized_frame is None:
		#wait till initialization is not completed
		continue 
	
	# do something with stabilized frame here

        # write stabilized frame to writer
        writer.write(stabilized_frame)
	
	cv2.imshow("Stabilized Frame", frame)
	# Show output window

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


