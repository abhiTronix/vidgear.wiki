<h1 align="center">
  <img src="https://abhitronix.github.io/img/vidgear/vidgear logo.svg" alt="VidGear Logo" width="50%"/>
</h1>

# Multi-Server Mode for NetGear API 

_This mode is an exclusive designed NetGear API for robustly handling Multiple Servers at once, through Publish/Subscribe (`zmq.PUB/zmq.SUB`) and Request/Reply(`zmq.REQ/zmq.REP`) messaging patterns, thereby providing access to seamless Live Streams across the various device in a network at the same time._ **This mode can be easily activated through `multiserver_mode` boolean attribute in [**option](netgear#parameters-and-attributes-wrench) dictionary parameter of the Netgear API during its initialization.**

### Key Points
* Enables Multiple Server messaging support with a single client.
* Ability to [send any additional data](#2-advanced-multi-server-mode-implementation-with-custom-message-transfer-and-filter-support) of any datatype along with frames in real-time.
* Number of Servers can be extended to several 100s depending upon your System Hardware and requirements.
* Employs **Publish/Subscribe & Request/Reply** messaging patterns.
* Each new Server on the network can be identified on the single Client's end by using its **unique port address**.
* API actively tracks the current state of each connected Server. 
* If all the connected servers on the network get disconnected, the client itself automatically exits to save resources. 

&nbsp;

---

### Important :warning:

* **In Multi-Server Mode:**
    * _A unique [`port`](netgear#parameters-and-attributes-wrench) address MUST be assigned to each Server on the network. **NOT a single port address must match!**_
    * _A list/tuple of [`port`](netgear#parameters-and-attributes-wrench) addresses of each connected Server must be provided at Client's end._
    * _The network IP [`address`](netgear#parameters-and-attributes-wrench) value of each Server MUST exactly match the Client._ 
    * _If all the connected servers on the network get disconnected, the Client itself automatically exits to save resources._
* ***This feature as of now only available with the [`testing`](https://github.com/abhiTronix/vidgear/tree/testing) branch only!***
* _In Multi-Server Mode, even it is not advisable, when you're running all Multiple Servers and the Client on same local machine/system in different command-line windows, Avoid using NetGear API with other VidGear APIs (such as CamGear, PiGear) but instead stick to simple OpenCV methods(_usage given below_) to avoid undesired latency due to multiple threads._
---

&nbsp;

## Parameters:

**To manipulate this exclusive Multi-Server Mode, NetGear API currently provide following attribute of the [**option](netgear#parameters-and-attributes-wrench) dictionary parameters:**

* `multiserver_mode` (_bool_): This attribute activates Multi-Server Mode if it is set to `True`. Its usage is as follows:
    ```python
    options = {'multiserver_mode':True} #activates Multi-Server Mode
    ```
    **:bulb: See its usage example [below](#1-implementation-using-opencv-with-netgear-api)**

* `filter` (_string_): A custom user-defined filter to allow only specific Server port at the Clients-End in Multi-Server Mode. Therefore only Server port for certain signature/value will be allowed to send data to the client.  It can be used as follows:
  ```python
  options = {'multiserver_mode':True, 'filter':'5565'} #activate Multi-Server Mode and set filter to allow data from port 5565 only
  ```

  **:bulb: See its usage example [below](#2-implementation-using-various-vidgear-apis-with-netgear-api)**

&nbsp;


# Usage:

_**:bulb:NOTE:** For sake of simplicity in these examples, **We will use only two unique Servers, but the number of these Servers can be extended to several numbers depending upon your requirements and System configurations.** All of these Servers can transfer frames to a sole Client at the same time, that will be displaying received outputs as a montage(multiple frames concatenated together)._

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

## 1. Multi-Server Mode implementation using OpenCV with NetGear API:

_In this example, we will capture live frames from Multiple Systems(a.k.a Servers) with a webcam using **OpenCV computer vision library** and then transferred over the network to another system(a.k.a Client) at the same time through NetGear API using its Multi-Server Mode through **Request/Reply** Messaging pattern with insignificant latency.._

### A. Client's End Code:
Open a terminal on the System(_a Client, where you want to display the input frames received from Multiple Servers_) and execute the following python code. **Remember the IP-address of this system(_required at Server's end_) by executing the command: _'`hostname -I`'_** and also replace it in the following code: 


**Note::bulb:** *For building montages with simplicity, We are going to use `imutils` python library function to build montages by concatenating various output video frames received from different servers together. Therefore, Kindly install this library with `pip install imutils`.*

```python
# import libraries
# import libraries
from vidgear.gears import NetGear
from imutils import build_montages
import cv2

#activate multiserver_mode
options = {'multiserver_mode': True}

#Change the Client with your system IP address and port address of each unique Server((5566,5567) in our case), plus activate pattern Request/Reply(`1`), `recieve_mode`, and `logging` for debugging
client = NetGear(address = 192.168.x.x, port = (5566,5567), protocol = 'tcp', pattern = 1, receive_mode = True, **options) 

#define frame received dict
frame_dict = {}

# infinite loop until [Ctrl+C] is pressed
while True:
	try:
		# receive data
		data = client.recv()

		# check if data received isn't None
		if data is None:
			break

		# extract unique port address and its respective frame
		unique_address, frame = data


		# do something with extracted frame here


		#get extracted frame's shape
		(h, w) = frame.shape[:2]

		# update the extracted frame in the frame dictionary
		frame_dict[unique_address] = frame
	 
		# build a montage using data dictionary
		montages = build_montages(frame_dict.values(), (w, h), (2, 1))
	 
		# display the montage(s) on the screen
		for (i, montage) in enumerate(montages):

			cv2.imshow("Montage Footage {}".format(i), montage)

		# detect any keypress
		cv2.waitKey(1) & 0xFF

	except KeyboardInterrupt:
		break

# finally safely close client and release resources
cv2.destroyAllWindows()
client.close()

```
&nbsp;

### B1. Server-1's End Code:

Open the terminal on System-1 (Server-1)  with a webcam connected to it and execute the following python code. **Also, remember to assign and write down a unique port address(_required by Client to identify this system_) and replace the IP address with Client's IP address copied earlier**   

```python
# import libraries
from vidgear.gears import NetGear
import cv2

#Open live video stream from device at index 0
stream = cv2.VideoCapture(0) 

#activate multiserver_mode
options = {'multiserver_mode': True}

#change following IP address '192.168.1.xxx' with Client's IP address and assign unique port address(for e.g 5566).
server = NetGear(address = 192.168.x.x, port = '5566', protocol = 'tcp',  pattern = 1, receive_mode = False, **options) # and keep rest of settings similar to Client

# infinite loop until [Ctrl+C] is pressed
while True:
	try: 
		(grabbed, frame) = stream.read()
		# read frames

		# check if frame is not grabbed
		if not grabbed:
			#if True break the infinite loop
			break

		# do something with frame here

		# send frame through server
		server.send(frame)
	
	except KeyboardInterrupt:
		#break the infinite loop
		break

# safely close video stream.
stream.release()
# safely close server-1
server.close()
```
&nbsp;

### B2. Server-2's End Code:

Similarily, Open the terminal on System-2 (Server-2) also with a webcam connected to it and execute the following python code. **Also, remember to assign and write down a unique port address(_different from System-1_) and replace the IP address with Client's IP address copied earlier**   

```python
# import libraries
from vidgear.gears import NetGear
import cv2

#Open live video stream from device at index 1
stream = cv2.VideoCapture(1) 

#activate multiserver_mode
options = {'multiserver_mode': True}

#change following IP address '192.168.1.xxx' with Client's IP address and assign unique port address(for e.g 5566).
server = NetGear(address = 192.168.x.x, port = '5567', protocol = 'tcp',  pattern = 1, receive_mode = False, **options) # and keep rest of settings similar to Client

# infinite loop until [Ctrl+C] is pressed
while True:
	try: 
		(grabbed, frame) = stream.read()
		# read frames

		# check if frame is not grabbed
		if not grabbed:
			#if True break the infinite loop
			break

		# do something with frame here

		# send frame through server
		server.send(frame)
	
	except KeyboardInterrupt:
		#break the infinite loop
		break

# safely close video stream.
stream.release()
# safely close server-1
server.close()
```


&nbsp; 



## 2. Advanced Multi-Server Mode implementation with Custom Message Transfer and Filter Support:

**Tip:bulb:: Remember you can send any type of additional data of any datatype along with the frame, for example, `dict, list, tuple,string, int etc` !**

#### In this example we will perform following tasks:
* _**We will capture live frames and additional data(text message in this example) using [`message` parameter in `send()` function](https://github.com/abhiTronix/vidgear/blob/8f7153cbd822da9a669cd292dc46ae4cdb8e457d/vidgear/gears/netgear.py#L423) of NetGear API**, from different Servers(consisting of a Raspberry Pi with RaspiCamera Module and a PC with webcam) and then pipe them over the network to another remote system(a.k.a Client) at the realtime._
* _**We are going to implement a [`filter`](#parameters)** at Client's end to filter out input data from only one of the give Servers_

### A. Client's End Code:
Open a terminal on the remote System(_a Client, where you want to display the input frames and additional data received from Multiple Servers_) and execute the following python code. **Remember the IP-address of this system(_required at Server's end_) by executing the command _'`hostname -I`'_** and also replace it in the following code: 


**Note::bulb:** *For building montages with simplicity, We are going to use `imutils` python library function to build montages by concatenating various output video frames received from different servers together. Therefore, Kindly install this library with `pip install imutils`.*

```python
# import libraries
from vidgear.gears import NetGear
from imutils import build_montages
import cv2

#activate multiserver_mode and filter 5567
options = {'multiserver_mode': True, 'filter': 5567, 'flag' : 0, 'copy' : False, 'track' : False}

#Change the Client with your system IP address and port address of each unique Server((5566,5567) in our case), plus activate pattern Pub/Sub(`2`), `recieve_mode`, and `logging` for debugging
client = NetGear(address = 192.168.x.x, port = (5566,5567), protocol = 'tcp', pattern = 2, receive_mode = True, **options) 

#define frame received dict
frame_dict = {}

# infinite loop until [Ctrl+C] is pressed
while True:
	try:
		# receive data
		data = client.recv()

		# check if data received isn't None2
		if data is None:
			break

		# extract unique port address and its respective frame and received data
		unique_address, received_data, frame = data


		# do something with extracted frame and data here

		cv2.putText(frame, received_data, (10, frame.shape[0] - 10),cv2.FONT_HERSHEY_SIMPLEX, 0.6, (0,255,0),2)


		#get extracted frame's shape
		(h, w) = frame.shape[:2]

		# update the extracted frame in the frame dictionary
		frame_dict[unique_address] = frame
	 
		# build a montage using data dictionary
		montages = build_montages(frame_dict.values(), (w, h), (2, 1))
	 
		# display the montage(s) on the screen
		for (i, montage) in enumerate(montages):

			cv2.imshow("Montage Footage {}".format(i), montage)

		# detect any keypress
		cv2.waitKey(1) & 0xFF

	except KeyboardInterrupt:
		break

# finally safely close client and release resources
cv2.destroyAllWindows()
client.close()
```
&nbsp;

### B1. Server-1's End Code:

Open the terminal on System-1 (Server-1)  with a webcam connected to it and execute the following python code. **Also, remember to assign and write down a unique port address(_required by Client to identify this system_) and replace the IP address with Client's IP address copied earlier**   

```python
# import libraries
from vidgear.gears import NetGear
from vidgear.gears import CamGear
import cv2

#Open live video stream from device at index 0
stream = cv2.VideoCapture(0) 

#activate multiserver_mode
options = {'multiserver_mode': True, 'flag' : 0, 'copy' : False, 'track' : False}

#change following IP address '192.168.1.xxx' with Client's IP address and assign unique port address(for e.g 5566).
server = NetGear(address = 192.168.x.x, port = '5566', protocol = 'tcp',  pattern = 2, receive_mode = False, **options) # and keep rest of settings similar to Client

# infinite loop until [Ctrl+C] is pressed
while True:
	try: 
		(grabbed, frame) = stream.read()
		# read frames

		# check if frame is not grabbed
		if not grabbed:
			#if True break the infinite loop
			break

		# do something with frame and data(to be sent) here

		text = "Hello, I'm Server-1 at Port Address: 5566."

		# send frame and data through server
		server.send(frame, message = text)
	
	except KeyboardInterrupt:
		#break the infinite loop
		break

# safely close video stream.
stream.release()
# safely close server-1
server.close()
```
&nbsp;

### B2. Server-2's End Code:

Now, Open the terminal on System-2 (Server-2) on a Raspberry Pi with Raspi-Camera Module connected to it and execute the following python code. **Also, remember to assign and write down a unique port address(_different from System-1_) and replace the IP address with Client's IP address copied earlier**   

```python
# import libraries
from vidgear.gears import NetGear
from vidgear.gears import PiGear
import cv2

#Open live video stream on Raspberry Pi Camera Module
stream = PiGear(resolution=(640, 480), framerate=60).start()

#activate multiserver_mode
options = {'multiserver_mode': True, 'flag' : 0, 'copy' : False, 'track' : False}

#change following IP address '192.168.1.xxx' with Client's IP address and assign unique port address(for e.g 5567) which is different from server-1.
server = NetGear(address = '192.168.1.xxx', port = '5567', protocol = 'tcp',  pattern = 2, receive_mode = False, logging = True, **options) # and keep rest of settings similar to Client

# infinite loop until [Ctrl+C] is pressed
while True:
	try: 
		frame = stream.read()
		# read frames

		# check if frame is not grabbed
		if frame is None:
			#if True break the infinite loop
			break


		# do something with frame and data(to be sent) here

		text = "Hello, I'm Server-2 at Port Address: 5567."

		# send frame and data through server
		server.send(frame, message = text)
	
	except KeyboardInterrupt:
		#break the infinite loop
		break

# safely close video stream.
stream.stop()
# safely close server-2
server.close()
```

&nbsp; 