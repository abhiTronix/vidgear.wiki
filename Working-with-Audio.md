<h1 align="center">
  <img src="https://abhitronix.github.io/img/vidgear/vidgear logo.svg" alt="VidGear Logo" width="50%"/>
</h1>


## A. Live Audio Input to WriteGear Class:

`WriteGear` powerful API allows us to exploit almost all available parameters available within FFmpeg that you can think of in [Compression Mode](https://github.com/abhiTronix/vidgear/wiki/Compression-Mode:-FFmpeg). Hence processing, encoding and combining audio with video input is pretty much straightforward. 

_This wiki page is just an example of what can be done with powerful WriteGear Class. So just Tinker with various FFmpeg parameters on WriteGear yourself, and can see what works and whatnot and share your results!_ :headphones:   

&nbsp;

---

### :warning: Important:
* **Remember: This feature as of now is available with [`testing`](https://github.com/abhiTronix/vidgear/tree/testing) branch only!**
* **This feature MUST require FFmpeg installation. Follow this [WIKI](https://github.com/abhiTronix/vidgear/wiki/FFmpeg-Installation) for FFmpeg installation.**

---
&nbsp;

### 1. Firstly, Kindly clone and install the `testing` branch as follows:
```sh
git clone git clone https://github.com/abhiTronix/vidgear.git
cd testing
git checkout testing
sudo pip install .
cd
```
&nbsp;

### 2. Then, Locate your webcam device sound card using `arecord -L` command using the terminal. 
* Note down the Sound card value, it may be similar to this  `plughw:CARD=CAMERA,DEV=0`
&nbsp;

---

### Tip: :bulb:

* **Input options:** The only useful audio input options for ALSA input are `-ar` (_audio sample rate_) and `-ac` (_audio channels_).

* Specifying audio sampling rate/frequency will force the audio card to record the audio at that specified rate. Usually the default value is `"44100"` (Hz) but `"48000"`(Hz) works, so chose wisely. Specifying audio channels will force the audio card to record the audio as mono, stereo or even 2.1/5.1 (_if supported by your audio card_). Usually the default value is `"1"` (mono) for Mic input and `"2"` (stereo) for Line-In input.

* Go through [FFmpeg docs](https://ffmpeg.org/ffmpeg.html) for more of such options.
 
---
&nbsp;

### 3. Finally, run this Example Algorithm:

```python
from vidgear.gears import VideoGear
from vidgear.gears import WriteGear
import cv2

stream = VideoGear(source=0).start() #Open live webcam video stream on first index(i.e. 0) device


output_params = {'-thread_queue_size': '512', '-f': 'alsa', '-ac': '1', '-ar': '48000', '-i': 'plughw:CARD=CAMERA,DEV=0'}  # change this with your webcam soundcard

writer = WriteGear(output_filename = 'Output.mp4', logging = True, **output_params) #Define writer 

# infinite loop
while True:
	
	frame = stream.read()
	# read frames

	# check if frame is None
	if frame is None:
		#if True break the infinite loop
		break
	
	# do something with frame here

	# write frame to writer
	writer.write(frame) 
	   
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


