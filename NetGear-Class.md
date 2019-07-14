# NetGear :gear: 
This class enables real-time synchronous video frames transferring between interconnecting systems over the network in vidgear by implementing a high-level wrapper around [**PyZmQ**](https://github.com/zeromq/pyzmq) that contains python bindings for [**ZeroMQ**](http://zeromq.org/) - a high-performance asynchronous broker-less messaging library, aimed at use in distributed or concurrent applications.
&nbsp; 

### Modes:
**NetGear class have two mode of operations:**
1) **Server End a.k.a `Send Mode`** which uses `send()` function to send data to the client(s).
2) **Client End a.k.a `Receive Mode`** which uses `recv()` function to receive data sent by server.

only one of the given modes/functions can be activated at initialization of Netgear class by using the `receive_mode` boolean parameter.

&nbsp; 

---
### Important: :warning:  

* **Remember: This feature/Class as of now is available with [`testing`](https://github.com/abhiTronix/vidgear/tree/testing) branch only!**

* **When compiling pyzmq (e.g. installing with pip on Linux), it is generally recommended that zeromq be installed separately, via homebrew, apt, yum, etc:**
  ```shell
   # Debian-based
   sudo apt-get install libzmq3-dev
    
   # RHEL-based
   sudo yum install libzmq3-devel
   ````

   **If this is not available, pyzmq will try to build libzmq as a Python Extension, though this is not guaranteed to work.**

* **Settings/parameter at Server end must exactly match with Settings/parameters at Client(s) end(except `receive_mode` boolean parameter) and vice-versa, otherwise it may result in multiple errors or no output.**

* **Only one of NetGear mode can be activated during Class Initialization. Thereby only either of two functions (i.e. `send()` and `recv()`) can be accessed at any given instance based on mode currently activated. Trying to access any of the given functions in another non-valid mode (_for e.g using `send()` function in Receive Mode_) will result in ERROR!**
---

&nbsp; 

### Features
- enables synchronous video frames transferring between interconnecting systems over the network
- a high-level wrapper around PyZmQ that contains python bindings for ZeroMQ
- operates either in **Server/`Send Mode` or Client/`Receive Mode`**
- robust high-speed frame capturing with minimum latency and memory constraints.
- by default enabled Threading and threaded Queue Mode for `recv()` function
- the server can remotely terminate all client(s) streams at once.
- can communicate bidirectionally, even when frame transferring is occurring
- support two messaging patterns: **`zmq.PAIR` and `zmq.REQ/zmq.REP`**.



&nbsp; 

## Importing:

You can easily import this class into your python project as follows:
```python
from vidgear.gears import NetGear
```

&nbsp; 

# Usage: :hammer: 

### Firstly, Kindly clone and install the `testing` branch as follows:

```sh
git clone git clone https://github.com/abhiTronix/vidgear.git
cd testing
git checkout testing
sudo pip install .
cd
```

## 1. Basic Usage:

### A. Server End:(Bare-Minimum example)

Open your favorite terminal and execute the following python code:

**Note::bulb:** _You can end streaming anytime on both server and client side by pressing [Ctrl+c] on your keyboard!_ 

```python
# import libraries
from vidgear.gears import VideoGear
from vidgear.gears import NetGear

stream = VideoGear(source='test.mp4').start() #Open any video stream
server = NetGear() #Define netgear server with default settings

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
stream.release()
# safely close server
writer.close()
```
### B. Client End:(Bare-Minimum example)

Then open another terminal on the same system and execute the following python code and see the output:

```python
# import libraries
from vidgear.gears import NetGear
import cv2

#define netgear client with `receive_mode = True` and default settings
client = NetGear(receive_mode = True)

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


## 2. Advanced Usage:
## Usage with VidGear Classes:

### A. Server End:
Open the terminal on System-1 (Server) and execute the following python code. **Also, remember to write down the IP-address of Serve by executing the command: '`hostname -I`' and replace it in the following code:**   

```python
# import libraries
from vidgear.gears import VideoGear
from vidgear.gears import NetGear

stream = VideoGear(source='test.mp4').start() #Open any video stream

options = {flag = '0', copy = False, track = False}
#change following IP address '192.168.1.xxx' with yours
server = NetGear(address = '192.168.1.xxx', port = '5454', protocol = 'tcp',  pattern = 0, receive_mode = False, logging = True, **options) #Define netgear server at your system IP address.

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
stream.release()
# safely close server
writer.close()
```
### B. Client End:

**Then open terminal on the System-2(Client) and replace IP address with Server's IP address and execute the following python code and see the output:**

```python
# import libraries
from vidgear.gears import NetGear
from vidgear.gears import WriteGear
import cv2

options = {flag = '0', copy = False, track = False}
#change following IP address '192.168.1.xxx' with yours
client = NetGear(address = '192.168.1.xxx', port = '5454', protocol = 'tcp',  pattern = 0, receive_mode = True, logging = True, **options) #Define netgear client at Server IP address.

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


## Usage with OpenCV Library:

### A. For Server End:
```python
# import libraries
from vidgear.gears import NetGear
import cv2

stream = cv2.VideoCapture('/home/abhishek/r.mp4') #Open any video stream

sender = NetGear(address = 'localhost', port = '5000', protocol = 'tcp',  pattern = 0, receive_mode = False, logging = True, **options) #Define writer

while True:
	try: 
		(grabbed, frame) = stream.read()
		# read frames
		# check if frame empty
		if not grabbed:
			#if True break the infinite loop
			break
		write = writer.send(frame)
	except KeyboardInterrupt:
		break
stream.release()
writer.close()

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

3. **`**options`**(dict): can be used to passed tweaked parameters to ScreenGear Class. This dict provides the flexibility to directly set the dimensions of the region to be cast of the given monitor(More information can be found [here](https://python-mss.readthedocs.io/api.html#mss.tools.mss.base.MSSMixin.monitors)) and also supports various special parameter to tweak properties of ScreenGear Class itself. All these parameters can be passed using `**option` attribute as follows*:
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