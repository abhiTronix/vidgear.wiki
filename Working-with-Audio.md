<h1 align="center">
  <img src="https://abhitronix.github.io/img/vidgear/vidgear logo.svg" alt="VidGear Logo" width="50%"/>
</h1>


# Live Audio Input to WriteGear Class:

&nbsp;

_**:hand::warning: This Wiki page is limited to WriteGear API's Frame Writer pipeline only, For more complex commands/Advanced Standalone usage see [Custom FFmpeg Commands in WriteGear API](https://github.com/abhiTronix/vidgear/wiki/Custom-FFmpeg-Commands-in-WriteGear-API#custom-ffmpeg-commands-in-writegear-api)**_

&nbsp;

`WriteGear` powerful API allows us to exploit almost all available parameters available within FFmpeg that you can think of with its [Compression Mode](https://github.com/abhiTronix/vidgear/wiki/Compression-Mode:-FFmpeg). Hence processing, encoding and combining audio with video input is pretty much straightforward.     

---

### :warning: Important Information:

* *This feature MUST require FFmpeg installation. Follow this [WIKI](https://github.com/abhiTronix/vidgear/wiki/FFmpeg-Installation) for FFmpeg installation.*

* 📢 _This wiki page is just an example of what can be done with powerful WriteGear Class. So just Tinker with various FFmpeg parameters on WriteGear yourself, and can see what works and whatnot and share your results!_ 👊

* *These instructions will assume that you already have appropriate audio & video drivers and softwares installed on your machine.*

* *These instructions are Linux machines specific only.*

---

&nbsp;

&nbsp;

### Step-1 -  Locate your Sound Card: 

* Note down the Sound Card value using `arecord -L` command on the your Linux terminal. 
* It may be similar to this  `plughw:CARD=CAMERA,DEV=0`

&nbsp;

### Step-2 - Usage Example:

&nbsp;

---
### Tips: :bulb:

* _WriteGear contains [`**output_param`](https://github.com/abhiTronix/vidgear/wiki/WriteGear#parameters-and-attributes-wrench) dictionary parameter, in which the desired FFmpeg Parameters can be passed._

* _**Additional Input options:** The useful audio input options for ALSA input are `-ar` (_audio sample rate_) and `-ac` (_audio channels_). Specifying audio sampling rate/frequency will force the audio card to record the audio at that specified rate. Usually the default value is `"44100"` (Hz) but `"48000"`(Hz) works, so chose wisely. Specifying audio channels will force the audio card to record the audio as mono, stereo or even 2.1/5.1 (_if supported by your audio card_). Usually the default value is `"1"` (mono) for Mic input and `"2"` (stereo) for Line-In input._

* _Go through [FFmpeg docs](https://ffmpeg.org/ffmpeg.html) for more of such options._
 ---

&nbsp;

In this example code, we will merge the audio from the source device(for e.g Webcam inbuilt mic) to the output of a Video Source(for e.g external webcam) in real time and save it into a valid video output file format(for e.g `.mp4`).

```python
from vidgear.gears import VideoGear
from vidgear.gears import WriteGear
import cv2

# #Open live webcam video stream on first index(i.e. 0) device
stream = VideoGear(source=0).start() 

# change with your webcam soundcard, plus add additional settings according to your requirements
output_params = {'-thread_queue_size': '512', '-f': 'alsa', '-ac': '1', '-ar': '48000', '-i': 'plughw:CARD=CAMERA,DEV=0'}  

# create WriteGear  API instance
writer = WriteGear(output_filename = 'Output.mp4', logging = True, **output_params) #Define writer 

# start infinite loop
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


