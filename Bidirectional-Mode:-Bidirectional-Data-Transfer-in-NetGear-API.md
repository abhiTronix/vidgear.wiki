<h1 align="center">
  <img src="https://abhitronix.github.io/img/vidgear/vidgear logo.svg" alt="VidGear Logo" width="50%"/>
</h1>

# Bi-directional Mode: Bidirectional Data Transfer in NetGear API

**Bi-directional Mode** _provides seamless support for bi-directional data transmission between receiver(client) and sender(server) through bi-directional synchronous messaging patterns such as `zmq.PAIR` (ZMQ Pair Pattern) & `zmq.REQ/zmq.REP` (ZMQ Request/Reply Pattern). Using this mode the User can now send data(of any datatype) from  `send()` function at Server's end through its **`message`** parameter to Client and `recv()` function's **`return_data**` parameter at Client's end to return data back to Server easily. **This mode can be easily activated through `'bidirectional_mode'` boolean attribute in [**option](netgear#parameters-and-attributes-wrench) dictionary parameter of the Netgear API during its initialization.**_

&nbsp;

### Key Features:
* enables seamless bi-directional data transmission 
* Support for `zmq.PAIR` & `zmq.REQ/zmq.REP` messaging patterns only.
* Support for sending data of any datatype.
* Minimum hassle and extremely easy to enable and use.

&nbsp;


---

### Important :warning:

* **In Bi-directional Mode:**
  * _`zmq.PAIR` (ZMQ Pair) & `zmq.REQ/zmq.REP` (ZMQ Request/Reply) are only supported messaging patterns. Accessing this mode in any other messaging pattern will result in **ValueError**._
  * _[_Multi-Server mode_](https://github.com/abhiTronix/vidgear/wiki/Multi-Server-Mode-for-NetGear-API) is **NOT** supported with this mode due to incompatibility. **:warning: If both modes enabled at the same time then Bi-directional Mode will be DISABLED automatically.**_

*  **Bi-directional Mode will lead to additional LATENCY depending upon the size of the data being transfer bidirectionally. User discretion is advised.**

* ***This feature as of now only available with the [`testing`](https://github.com/abhiTronix/vidgear/tree/testing) branch only!***

---
&nbsp;

## Attributes & Parameters:

### Attributes:
**To enable this exclusive Bi-directional Mode, NetGear API currently provide following attribute of the [**option](netgear#parameters-and-attributes-wrench) dictionary parameters:**

* **`bidectional_mode`** (_bool_): This attribute enables Bi-directional Mode for bi-directional data transmission. Its usage is as follows:
    ```python
    options = {'bidectional_mode':True} #activates Bi-directional Mode
    ```
    **:bulb: See its usage example [below](#usage)**

### Parameters:
**To send data bidirectional, NetGear API provides following two exclusive parameters:**

* **`message`:** [For Server's end] enables us to send data(_of any datatype_) directly to `recv()` function at Client's end through `send()` function. **See its usage example [below](#usage)**

* **`return_data`:** [For Client's end] enables us to send data(_of any datatype_) directly to `send()` function at Server's through `recv()` function. **See its usage example [below](#usage)**

&nbsp;

# Usage:

_**:bulb:NOTE:** For sake of simplicity in these examples, We will be using a bare minimum example, but an [**advanced examples/configurations**](https://github.com/abhiTronix/vidgear/wiki/NetGear#2-advanced-usage-flexible-parameter-control) are also supported in the samiliar manner._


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

## 1. Bidirectional Data Transfer

_In this Bare-Minimum example, we will be bidirectionally transfering data in NetGear API by implementing realtime forward and reverse communication between Server's and Client's end. This can be visualized as follows:_

<h3 align="center">
  <img src="https://raw.githubusercontent.com/abhiTronix/Imbakup/master/Images/bidir.png" alt="Bi-directional Mode" width="80%"/>
</h3>

_Also, we will be utilizing `send()` function at Server's end for sending data through its `message` parameter to Client and `recv()` function's `return_data` parameter at Cient's end to return data back to Server, all using `zmq.REQ/zmq.REP` messaging pattern._

&nbsp;

**Note :writing_hand: :** _Again, For the sake of simpilicity, we will be utilizing a simple text(_string_) as data in this bare minimum example. **But any data of any known valid datatypes(_such as list, dict etc._) are supported by this mode!**_

&nbsp;

### A. Server End:(Bare-Minimum example)

Open your favorite terminal and execute the following python code:

**Note::bulb:** _You can end streaming anytime on both server and client-side by pressing [Ctrl+c] on your keyboard!_ 

```python
# import libraries
from vidgear.gears import VideoGear
from vidgear.gears import NetGear

options = {'bidirectional_mode': True} #activate bidirectional mode

stream = VideoGear(source='test.mp4').start() #Open any video stream
server = NetGear(pattern = 1, logging = True, **options) #Define netgear server and `zmq.REQ/zmq.REP` messaging pattern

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

		#prepare data to be sent
		target_data = 'Hello, I am a Server.'

		# send frame & data and also recieve data from client
		recv_data = server.send(frame, message = target_data)

		#print data just recieved from client
		if not(recv_data is None): print(recv_data)
	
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

options = {'bidirectional_mode': True} #activate bidirectional mode

#define netgear client with `receive_mode = True` and same parameters as server
client = NetGear(pattern = 1, receive_mode = True, logging = True, **options)

# infinite loop
while True:
	#prepare data to be sent
	target_data = "Hi, I am a Client here."

	# receive frames & data from server and also send our data
	data = client.recv(return_data = target_data)

	# check if data is None
	if data is None:
		#if True break the infinite loop
		break

	#extract server_data & frame from data
	server_data, frame = data

	# also check if frame is None
	if frame is None:
		#if True break the infinite loop
		break

	# print recieved server data
	if not(server_data is None): print(server_data)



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