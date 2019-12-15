<h1 align="center">
  <img src="https://abhitronix.github.io/img/vidgear/vidgear logo.svg" alt="VidGear Logo" width="50%"/>
</h1>

# NetGear API 

NetGear is exclusively designed to transfer video frames & data synchronously _(Pair & Request/Reply)_ as well as asynchronously _(Publish/Subscribe)_ between various interconnecting systems over the network in real-time. This is achieved by implementing a high-level wrapper around [PyZmQ](https://github.com/zeromq/pyzmq) python library that contains python bindings for [ZeroMQ](http://zeromq.org/) - a high-performance asynchronous distributed messaging library that aim to be used in distributed or concurrent applications.  It provides a message queue, but unlike message-oriented middleware, a ZeroMQ system can run without a dedicated message broker. 

NetGear as of now **seamlessly supports three ZeroMQ messaging patterns:** 
* [**`zmq.PAIR`**](https://learning-0mq-with-pyzmq.readthedocs.io/en/latest/pyzmq/patterns/pair.html) _(ZMQ Pair Pattern)_ 
* [**`zmq.REQ/zmq.REP`**](https://learning-0mq-with-pyzmq.readthedocs.io/en/latest/pyzmq/patterns/client_server.html) _(ZMQ Request/Reply Pattern)_
* [**`zmq.PUB/zmq.SUB`**](https://learning-0mq-with-pyzmq.readthedocs.io/en/latest/pyzmq/patterns/pubsub.html) _(ZMQ Publish/Subscribe Pattern)_

whereas the **supported protocol are:** _**`tcp, upd, pgm, inproc, ipc`**_.

&nbsp; 

## Modes of Operation:

**1. PRIMARY MODES:** NetGear API primarily has two modes of operations:
  * **Send Mode:** which employs `send()` function to send video frames over the network. You can also use this function to send additional data _(along with video frames)_. **Activate this mode by setting `receive_mode = False`.**
  * **Receive Mode:** which employs `recv()` function to receive frames/data sent over the network with *Send Mode*. The mode sends back confirmation when the frame/data is received successfully. **Activate this mode by setting `receive_mode = True`.**

    :warning: **_Remember, Only one of the above primary mode can be activated during Netgear API initialization._**

**2. EXCLUSIVE MODES:** In addition to these primary modes, NetGear API offers exclusive mode for specific applications:

 * **Multi-Server Mode:** In this exclusive mode, NetGear API **robustly handles multiple servers at once** through Publish/Subscribe (zmq.PUB/zmq.SUB) and Request/Reply(zmq.REQ/zmq.REP) messaging patterns, thereby providing access to seamless Live Streams across the various device in a network at the same time. Each new Server on the network can be identified on the client's end by using its unique port address. Also, it exhibits a feature where if all the connected servers on the network get disconnected, the client itself automatically exits to save resources. **You can learn about this mode [here](https://github.com/abhiTronix/vidgear/wiki/Multi-Server-Mode-for-NetGear-API).**

* **Secure Mode:** In this exclusive mode, NetGear API **provides easy access to powerful, smart & secure ZeroMQ's Security Layers** in NetGear API that enables strong encryption on data, and (_as far as we know_) unbreakable authentication between the Server and the Client with the help of custom certificates/keys and brings cheap, standardized privacy and authentication for distributed systems over the network. It uses a new wire protocol, [**ZMTP 3.0**](http://zmtp.org/), that adds a security handshake to all ZeroMQ connections and a new security protocol, [**CurveZMQ**](http://curvezmq.org/), that implements "perfect forward security" between two ZeroMQ peers over a TCP connection. **Learn more about this mode [here](https://github.com/abhiTronix/vidgear/wiki/Secure-Mode:-Authentication-&-Data-Encryption-in-NetGear-API#secure-mode-authentication--data-encryption-in-netgear-api).**

* **Bi-directional Mode:** This exclusive mode **provides seamless support for bidirectional data transmission between receiver(client) and sender(server)** through bi-directional synchronous messaging patterns such as `zmq.PAIR` (ZMQ Pair Pattern) & `zmq.REQ/zmq.REP` (ZMQ Request/Reply Pattern). Using this mode the User can now send data(of any datatype) from  `send()` function at Server's end through its **`message`** parameter to Client and `recv()` function's **`return_data`** parameter at Client's end to return data back to Server easily. **You can learn more about this mode [here](https://github.com/abhiTronix/vidgear/wiki/Bidirectional-Mode%3A-Bidirectional-Data-Transfer-in-NetGear-API/).**

&nbsp; 

---
### Important: :warning:  

* **When compiling pyzmq (e.g. installing with pip on Linux), it is generally recommended that zeromq be installed separately, via homebrew, apt, yum, etc:**
  ```shell
   # Debian-based
   sudo apt-get install libzmq3-dev
    
   # RHEL-based
   sudo yum install libzmq3-devel
   ````

   **If this is not available, pyzmq will try to build `libzmq` as a Python Extension, though this is not guaranteed to work.**

* **Kindly go through each given [Usage Examples](#usage-hammer) thoroughly before using NetGear API. Incorrect settings/parameters may result in multiple errors or no output at all.**

* **Only either of two functions (i.e. `send()` and `recv()`) can be accessed at any given instance based on activated [primary mode](#modes-of-operation) during API Initialization. If you trying to access any of the given functions in a non-valid mode (_for e.g using `send()` function in Receive Mode_) will instantly result in Value ERROR!**
---

&nbsp; 

## Importing:

You can easily import NetGear as follows:
```python
from vidgear.gears import NetGear
```

&nbsp; 

# Usage: :hammer: 

## 1. Basic Usage:

### A. Server End:(Bare-Minimum example)

Open your favorite terminal and execute the following python code:

**Tip::bulb:** _You can end streaming anytime on both Server and Client by pressing [Ctrl+C] on your keyboard at Server's end!_ 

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

&nbsp; 

## 2. Advanced Usage: (flexible parameter control)

## Usage with other VidGear Gears:

### A. Client's End:
**Open a terminal on the System(a Client, where you want to display the input frames received from the Server) and execute the following python code:** _Also, Remember the IP-address of this system(required at Server's end) by executing the command: `hostname -I` and also replace it in the following code._

```python
# import libraries
from vidgear.gears import NetGear
import cv2

options = {'flag' : 0, 'copy' : False, 'track' : False}

#change following IP address '192.168.x.xxx' with yours
client = NetGear(address = '192.168.x.xxx', port = '5454', protocol = 'tcp',  pattern = 0, receive_mode = True, logging = True, **options) #Define netgear client at Server IP address.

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

### B. Server End:
**Now, Open the terminal on another System(_a Server, with a webcam connected to it_) and execute the following python code:** _Also, remember to replace the IP address in the following code with Client's IP address copied earlier_

**Tip::bulb:** _You can end streaming anytime on both Server and Client by pressing [Ctrl+C] on your keyboard at Server's end!_  

```python
# import libraries
from vidgear.gears import VideoGear
from vidgear.gears import NetGear

stream = VideoGear(source='test.mp4').start() #Open any video stream

options = {'flag' : 0, 'copy' : False, 'track' : False}

#change following IP address '192.168.x.xxx' with client's IP address
server = NetGear(address = '192.168.x.xxx', port = '5454', protocol = 'tcp',  pattern = 0, receive_mode = False, logging = True, **options) #Define netgear server at your system IP address.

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
&nbsp; 

## Usage with OpenCV Library:

### A. Client's End:

**Open a terminal on the System(a Client, where you want to display the input frames received from the Server) and execute the following python code:** _Also, Remember the IP-address of this system(required at Server's end) by executing the command: `hostname -I` and also replace it in the following code._

```python
# import libraries
from vidgear.gears import NetGear
import cv2

options = {'flag' : 0, 'copy' : False, 'track' : False}

#change following IP address '192.168.x.xxx' with yours
client = NetGear(address = '192.168.x.xxx', port = '5454', protocol = 'tcp',  pattern = 0, receive_mode = True, logging = True, **options) #Define netgear client at Server IP address.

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

### B. Server End:
**Now, Open the terminal on another System(_a Server, with a webcam connected to it_) and execute the following python code:** _Also, remember to replace the IP address in the following code with Client's IP address copied earlier_

**Tip::bulb:** _You can end streaming anytime on both Server and Client by pressing [Ctrl+C] on your keyboard at Server's end!_ 

```python
# import libraries
from vidgear.gears import NetGear
import cv2

stream = cv2.VideoCapture('test.mp4') #Open any video stream

options = {'flag' : 0, 'copy' : False, 'track' : False}

#change following IP address '192.168.x.xxx' with yours
server = NetGear(address = '192.168.x.xxx', port = '5454', protocol = 'tcp',  pattern = 0, receive_mode = False, logging = True, **options) #Define netgear server at your system IP address.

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

		# send frame to server
		server.send(frame)
	
	except KeyboardInterrupt:
		#break the infinite loop
		break

# safely close video stream
stream.release()
# safely close server
server.close()
```

&nbsp; 

## Parameters and Attributes: :wrench: 
1. **address** (_string_): sets the valid network address of the server/client. Network addresses unique identifiers across the network. Its default value is based on current primary mode, _i.e `'localhost'` for Send Mode and `'*'` for Receive Mode._

2. **port** (_string | list/tuple_): sets the valid network port of the server/client. A network port is a number that identifies one side of a connection between two devices on the network. It is used determine to which process or application a message should be delivered.

   **:warning:** In [**Multi-Server Mode**](https://github.com/abhiTronix/vidgear/wiki/Multi-Server-Mode-for-NetGear-API), a unique port number must be required for each connected server on the network, and a (list/tuple) of port addresses of each connected server is required at clients end at this parameter. See usage example [here](https://github.com/abhiTronix/vidgear/wiki/Multi-Server-Mode-for-NetGear-API#1-multi-server-mode-implementation-using-opencv-with-netgear-api)

3. **protocol** (_string_): sets the valid messaging protocol between server and client. A network protocol is a set of established rules that dictates how to format, transmit and receive data so computer network devices - from servers and routers to endpoints - can communicate regardless of the differences in their underlying infrastructures, designs or standards. **Supported protocol are: `'tcp', 'upd', 'pgm', 'inproc', 'ipc'`.** Its default value is `'tcp'`.

4. **pattern** (_int_): sets the supported messaging pattern(flow of communication) between server and client. Messaging patterns are the network-oriented architectural pattern that describes the flow of communication between interconnecting systems. NetGear provides access to ZeroMQ's pre-optimized sockets which enables you to take advantage of these patterns. Its default value is `0`(_i.e `zmq.PAIR`_). **The supported patterns are:**
   * **`0` _zmq.PAIR_:** (PAIR) In this pattern, the communication is bidirectional. There is no specific state stored within the socket. There can only be one connected peer. The server listens on a certain port and a client connects to it.
   * **`1` _zmq.REQ/zmq.REP_:** (Request/Reply) In this pattern, it employs `ZMQ REQ` sockets that can connect to many servers. The requests will be interleaved or distributed to both the servers. socket `zmq.REQ` will block send unless it has successfully received a reply back and socket `zmq.REP` will block on recv() unless it has received a request.
   * **`2` _zmq.PUB,zmq.SUB_:** (Publish/Subscribe) is another classic pattern where senders of messages, called _publishers_, do not program the messages to be sent directly to specific receivers, called _subscribers_. Messages are published without the knowledge of what or if any subscriber of that knowledge exists. A `ZMQ.SUB` can connect to multiple `ZMQ.PUB` (publishers). No single publisher overwhelms the subscriber. The messages from both publishers are interleaved.

5. **receive_mode** (_boolean_): set this flag to select the Netgear's Mode of operation. This basically activates `Receive Mode`(_if `True`_) and `Send Mode`(_if `False`_). Furthermore, `recv()` function will only work when this flag is enabled(_i.e. `Receive Mode`_) and `send()` function will only work when this flag is disabled(_i.e.`Send Mode`_). Its default value is `False`(_i.e. Send Mode is activated by default_).

6. ****options** (_dict_): can be used to pass vital parameters to NetGear API. This attribute provides us the flexibility to change various NetGear API's powerful internal properties and modes directly. **The supported attributes for this `**option` dictionary are as follows:**

      * **`multiserver_mode`**(_bool_): Activates exclusive [**Multi-Server Mode**](https://github.com/abhiTronix/vidgear/wiki/Multi-Server-Mode-for-NetGear-API) if it is set to `True`. **See its usage [here](https://github.com/abhiTronix/vidgear/wiki/Multi-Server-Mode-for-NetGear-API#usage)**

      * **`filter`**(_string_): In, [**Multi-Server Mode**](https://github.com/abhiTronix/vidgear/wiki/Multi-Server-Mode-for-NetGear-API), it sets a custom user-defined filter to allow only specific Server ports at the Clients-end. See its usage [here](https://github.com/abhiTronix/vidgear/wiki/Multi-Server-Mode-for-NetGear-API#parameters).

      * **`secure_mode`**(_integer_): This attribute activates and sets the exclusive [**Secure Mode**](https://github.com/abhiTronix/vidgear/wiki/Secure-Mode:-Authentication-&-Data-Encryption-in-NetGear-API) (_a.k.a ZMQ security Mechanism_). **Its possible values are:** `0`: _Grassland(no security)_ **&** `1`:_StoneHouse_ **&** `2`:_IronHouse_. **See its usage [here](https://github.com/abhiTronix/vidgear/wiki/Secure-Mode:-Authentication-&-Data-Encryption-in-NetGear-API#usage)** 

     * **`custom_cert_location`**(_string_): In [**Secure Mode**](https://github.com/abhiTronix/vidgear/wiki/Secure-Mode:-Authentication-&-Data-Encryption-in-NetGear-API), this attribute sets a custom user-defined location/path to directory to generate/store public+secret keypair/certificates. This will thereby creates a `.vidgear` folder(only if not available) at the given custom path and then use that directory for reading/writing new keypairs.

    * **`overwrite_cert`**(_bool_): In [**Secure Mode**](https://github.com/abhiTronix/vidgear/wiki/Secure-Mode:-Authentication-&-Data-Encryption-in-NetGear-API), This attribute sets whether to overwrite existing Public+Secret keypair/certificates for enhanced security at server-end only. If `True` a new keypair will be generated during initialization
    ***:warning: `overwrite_cert` param is disabled for client-end***

    * **`bidectional_mode`** (_bool_): This attribute enables [**Bi-directional Mode**](https://github.com/abhiTronix/vidgear/wiki/Bidirectional-Mode:-Bidirectional-Data-Transfer-in-NetGear-API#bi-directional-mode-bidirectional-data-transfer-in-netgear-api) for bi-directional data transmission. **See its usage [here](https://github.com/abhiTronix/vidgear/wiki/Bidirectional-Mode:-Bidirectional-Data-Transfer-in-NetGear-API#usage)**


    * **`force_terminate`**(_bool_): **[[Testing Branch only]](https://github.com/abhiTronix/vidgear#option-3-clone-the-repository)** At Server's End, this attribute enables easy server-side termination when network is too slow to respond. User can use this attribute at the Server-end to enable force socket termination if the Client getting frozen on termination due to significant latency in the network. This attribute is compatible with [all exclusive & primary modes ](https://github.com/abhiTronix/vidgear/wiki/NetGear#modes-of-operation). **Its usage is as follows:**
      ```python
      options = {'force_terminate':True} #activates server-side force termination
      ```
      **Note :writing_hand::** _`force_terminate` is disabled for local servers and is enabled by default for [**Bi-directional Mode**](https://github.com/abhiTronix/vidgear/wiki/Bidirectional-Mode:-Bidirectional-Data-Transfer-in-NetGear-API#bi-directional-mode-bidirectional-data-transfer-in-netgear-api)_

    * **`compression_format`**(_string_): **[For Server's End only]** This attribute activates compression with selected encoding format at the server's end. The possible values are `.jpg`, `.png`, `.bmp`. **:bulb: More information and usage example can be found [here](https://github.com/abhiTronix/vidgear/wiki/Compression-in-NetGear-API#parameters)**

    * **`compression_param`**(_int & list/tuple_): This attribute allow us to pass different Format-specific [encoding parameters _(such as  compression quality)_](https://docs.opencv.org/3.4/d4/da8/group__imgcodecs.html#ga461f9ac09887e47797a54567df3b8b63) and [decoding flags](https://docs.opencv.org/3.4/d4/da8/group__imgcodecs.html#ga26a67788faa58ade337f8d28ba0eb19e). **:bulb: More information and usage example can be found [here](https://github.com/abhiTronix/vidgear/wiki/Compression-in-NetGear-API#parameters)**

     * **`flag`**(_int_): It can be either `0` or `zmq.NOBLOCK`_( i.e. 1)_.
     * **`copy`**(_bool_): Should the message be received in a copying or non-copying manner? If `False` a Frame object is returned, if `True` a string copy of the message is returned.
     * **`track`**(_bool_): check if the message is tracked for notification that ZMQ has finished with it. (_ignored if copy=True_). **Tip:bulb::** More information can be found [here](https://pyzmq.readthedocs.io/en/latest/api/zmq.html)

7. **logging** (_boolean_): set this flag to `enable/disable` error logging essential for debugging. Its default value is `False`.