<h1 align="center">
  <img src="https://abhitronix.github.io/img/vidgear/vidgear logo.svg" alt="VidGear Logo" width="50%"/>
</h1>

# Frame Encoding/Decoding Compression capabilities for NetGear API

**NetGear API now supports real-time frame Encoding/Decoding compression capabilities for optimizing performance while sending the frames of large size directly over the network by encoding the frame before sending it and decoding it on the client's end automatically all in real-time.** This aid us to achieve better control over the quality of the frame being sent over the network and thereby helps in optimizing the performance at the cost of quality. Thereby with this feature, the user can now specify the format and other parameters _(such as compression level, compression type)_ for the outgoing frame over the network easily.

To achieve this NetGear API utilizes OpenCV's [`imencode`](https://docs.opencv.org/3.4/d4/da8/group__imgcodecs.html#ga26a67788faa58ade337f8d28ba0eb19e) & [`imdecode`](https://docs.opencv.org/3.4/d4/da8/group__imgcodecs.html#ga26a67788faa58ade337f8d28ba0eb19e) methods in conjunction with its flexible APIs at the Server's and Client's respectively. This feature can be easily activated through [**`'compression_format'`**](#parameters) string attribute in **option dictionary parameter at the Server's end of the Netgear API during its initialization.

&nbsp;

### Key Features:
- enables compression support through resal-time frame encoding on the server-side
- client-side decodes frame automatically based on the encoding used
-  Encoding and decoding supports all Format-specific flags
- support for JPG, PNG & BMP encoding formats 
- provides exclusive options attribute `compression_format` & `compression_param` to tweak this feature
- Compatible with any messaging pattern and exclusive Multi-Server mode 

### Important ⚠️ 
- **Only support for `JPG/JPEG`, `PNG` & `BMP` encoding formats as of now.**
- **Incorrect Format-specific parameters through `compression_param` attribute are skipped automatically.**
- _**This feature as of now only available with the testing branch only!**_

&nbsp;

## Parameters:

**To manipulate this feature, NetGear API currently provide following attribute of the [**option](netgear#parameters-and-attributes-wrench) dictionary parameters:**

* `compression_format` (_string_): **[For Server's End only]** This attribute activates compression with selected encoding format at the server's end. Its possible valid values are `'.jpg'`/`'.jpeg'`, `'.png'`, `'.bmp'`. Its usage is as follows:
    ```python
    options = {'compression_format': '.jpg'} #activates jpeg encoding
    ```
    **:bulb: See its usage example [below](#a-server-endbare-minimum-example)**

* `compression_param` (_int & list/tuple_): This attribute allow us to pass different Format-specific [encoding parameters _(such as  compression quality)_](https://docs.opencv.org/3.4/d4/da8/group__imgcodecs.html#ga461f9ac09887e47797a54567df3b8b63) and [decoding flags](https://docs.opencv.org/3.4/d4/da8/group__imgcodecs.html#ga26a67788faa58ade337f8d28ba0eb19e). It's usage is as below:

  **⚠️ _Wrong/Invalid Format-specific parameters or flag will be skipped/discarded automatically!_**

  * **Encoding Usage(For Server's end only):** Its value can be a **_list/tuple_** of parameter values for Encoding as follows:
    ```python
    options = {'compression_format': '.jpg', 'compression_param':[cv2.IMWRITE_JPEG_OPTIMIZE, 80]} #activate jpeg encoding optimizations and compression quality 80
    ```
    _💡 All supported encoding(`Imwrite`) Flags can be found [here](https://docs.opencv.org/3.4/d4/da8/group__imgcodecs.html#ga292d81be8d76901bff7988d18d2b42ac)_

  * **Decoding Usage(For Client's end only):** Its value can be a decoding flag _**integer**_ as follows:
    ```python
    options = {'compression_param':cv2.IMREAD_UNCHANGED} #decode image as is with alpha channel
    ```
    _💡 All supported decoding(`Imread`)Flags can be found [here](https://docs.opencv.org/3.4/d4/da8/group__imgcodecs.html#ga61d9b0126a3e57d9277ac48327799c80)_

&nbsp;

# Usage:

_**:bulb:NOTE:** For sake of simplicity in these examples, We will use a bare minimum example, but this feature can be activated/**compatible with any NetGear API messaging pattern and exclusive mode** like [_Multi-Server mode_](https://github.com/abhiTronix/vidgear/wiki/Multi-Server-Mode-for-NetGear-API) similarly._


&nbsp;

### Firstly, Kindly clone and install the `testing` branch as follows:

```sh
git clone https://github.com/abhiTronix/vidgear.git
cd vidgear
git checkout testing
sudo pip install .
cd
```

&nbsp;


_In this Bare-Minimum example we will send frames from Server's end with `jpeg` encoding and enable its optimizations at half compression quality(i.e. 50) and then decode it Client's end, all on our local system._

### A. Server End:(Bare-Minimum example)

Open your favorite terminal and execute the following python code:

**Note::bulb:** _You can end streaming anytime on both server and client-side by pressing [Ctrl+c] on your keyboard!_ 

```python
# import libraries
from vidgear.gears import VideoGear
from vidgear.gears import NetGear

 options = {'compression_format': '.jpg', 'compression_param':[cv2.IMWRITE_JPEG_OPTIMIZE, 50]} #activate jpeg encoding and specify parameters

stream = VideoGear(source='test.mp4').start() #Open any video stream
server = NetGear(pattern = 1, logging = True, **options) #Define netgear server 

# infinite loop until [Ctrl+C] is pressed
while True:
	try: 
		frame = stream.read()
		# read frames

		# check if frame is None
		if frame is None:
			#if True break the infinite loop
			break

		# do something with frame here

		# send frame to server
		server.send(frame)
	
	except KeyboardInterrupt:
		#break the infinite loop
		break

# safely close video stream
stream.stop()
# safely close server
server.close()
```
### B. Client End:(Bare-Minimum example)

Then open another terminal on the same system and execute the following python code and see the output:

```python
# import libraries
from vidgear.gears import NetGear
import cv2

options = {'compression_param':cv2.IMREAD_COLOR} #decode image as 3 channel BGR color image.


#define netgear client with `receive_mode = True`
client = NetGear(pattern = 1, receive_mode = True, logging = True, **options)

# infinite loop
while True:
	# receive frames from network
	frame = client.recv()

	# check if frame is None
	if frame is None:
		#if True break the infinite loop
		break

	# do something with frame here

	# Show output window
	cv2.imshow("Output Frame", frame)

	key = cv2.waitKey(1) & 0xFF
	# check for 'q' key-press
	if key == ord("q"):
		#if 'q' key-pressed break out
		break

# close output window
cv2.destroyAllWindows()
# safely close client
client.close()
```

&nbsp; 


