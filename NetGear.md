<h1 align="center">
  <img src="https://abhitronix.github.io/img/vidgear/vidgear logo.svg" alt="VidGear Logo" width="50%"/>
</h1>

# NetGear API 

NetGear is exclusively designed to transfer video frames & data synchronously _(Pair & Client/Server)_ as well as asynchronously _(Publish/Subscribe)_ between various interconnecting systems over the network in real-time. This is achieved by implementing a high-level wrapper around [PyZmQ](https://github.com/zeromq/pyzmq) python library that contains python bindings for [ZeroMQ](http://zeromq.org/) - a high-performance asynchronous distributed messaging library that aim to be used in distributed or concurrent applications.  It provides a message queue, but unlike message-oriented middleware, a ZeroMQ system can run without a dedicated message broker. 

Furthermore, NetGear as of now **seamlessly supports three ZeroMQ messaging patterns:** _i.e [**`zmq.PAIR`**](https://learning-0mq-with-pyzmq.readthedocs.io/en/latest/pyzmq/patterns/pair.html) (Pair)_, _[**`zmq.REQ/zmq.REP`**](https://learning-0mq-with-pyzmq.readthedocs.io/en/latest/pyzmq/patterns/client_server.html) (Client/Server)_, and _[**`zmq.PUB/zmq.SUB`**](https://learning-0mq-with-pyzmq.readthedocs.io/en/latest/pyzmq/patterns/pubsub.html) (Publish/Subscribe)_, whereas the **supported protocol are:** _**`tcp, upd, pgm, inproc, ipc`**_.

&nbsp; 

### Modes:

**1. PRIMARY MODES:** NetGear API primarily has two modes of operations:
  * **Send Mode:**(a.k.a Server configuration) which employs `send()` function to send frames to the client(s). You can use this function to send messages to the client(s) too.
  * **Receive Mode:**(a.k.a Client configuration) which employs `recv()` function to receive frames sent by server. The client sends back confirmation when the frame is received successfully.

    out of which only one of the given modes/functions can be activated at initialization of Netgear API by using the `receive_mode` boolean parameter.

**2. EXCLUSIVE MODES:** In addition to these primary modes, NetGear API offers few exclusive for specific applications:

 * **Multi-Server Mode:** In this exclusive mode, NetGear API robustly asynchronously handles multiple servers at once through exclusive Publish/Subscribe (`zmq.PUB/zmq.SUB`) messaging pattern thereby providing access to seamless Live Streams across the various device in a network at the same time. Each new Server on the network can be identified on the client's end by using its unique port address. Also, it exhibits a feature where if all the connected servers on the network get disconnected, the client itself automatically exits to save resources. This mode can be activated through `multiserver_mode` boolean attribute of the [**option](#parameters-and-attributes-wrench) dictionary parameter during Netgear API initialization. **You can learn about this mode [here](https://github.com/abhiTronix/vidgear/wiki/Multi-Server-Mode-for-NetGear-API).**

* **Secure Mode:** In this exclusive mode, NetGear API provides easy access to powerful, smart & secure ZeroMQ's Security Layers in NetGear API that enables strong encryption on data, and (as far as we know) unbreakable authentication between the Server and the Client with the help of custom certificates/keys and brings cheap, standardized privacy and authentication for distributed systems over the network.It uses a new wire protocol, [**ZMTP 3.0**](http://zmtp.org/), that adds a security handshake to all ZeroMQ connections and a new security protocol, [**CurveZMQ**](http://curvezmq.org/), that implements "perfect forward security" between two ZeroMQ peers over a TCP connection. **This mode can be easily activated through `secure_mode` integer attribute in [**option](netgear#parameters-and-attributes-wrench) dictionary parameter of the Netgear API during its initialization. Its possible values are:** `0`: Grassland(no security), `1`: StoneHouse, `2`: IronHouse_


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

   **If this is not available, pyzmq will try to build libzmq as a Python Extension, though this is not guaranteed to work.**

* **Kindly go through each given [Usage Examples](#usage-hammer) thoroughly before using NetGear API. Incorrect settings/parameters may result in multiple errors or no output.**

* **Only one of NetGear mode can be activated during NetGear Initialization. Thereby only either of two functions (i.e. `send()` and `recv()`) can be accessed at any given instance based on mode currently activated. Trying to access any of the given functions in another non-valid mode (_for e.g using `send()` function in Receive Mode_) will result in ERROR!**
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

**Note::bulb:** _You can end streaming anytime on both server and client-side by pressing [Ctrl+c] on your keyboard!_ 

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

### A. Server End:
Open the terminal on System-1 (Server) and execute the following python code. **Also, remember to write down the IP-address of Server by executing the command: '`hostname -I`' and replace it in the following code:**   

```python
# import libraries
from vidgear.gears import VideoGear
from vidgear.gears import NetGear

stream = VideoGear(source='test.mp4').start() #Open any video stream

options = {flag : 0, copy : False, track : False}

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
stream.stop()
# safely close server
server.close()
```
### B. Client End:

**Then open a terminal on the System-2(Client) and replace the IP address with Server's IP address and execute the following python code and see the output:**

```python
# import libraries
from vidgear.gears import NetGear
import cv2

options = {flag : 0, copy : False, track : False}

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
&nbsp; 

## Usage with OpenCV Library:

### A. Server End:
Open the terminal on System-1 (Server) and execute the following python code. **Also, remember to write down the IP-address of Server by executing the command: '`hostname -I`' and replace it in the following code:**   

```python
# import libraries
from vidgear.gears import NetGear
import cv2

stream = cv2.VideoCapture('test.mp4') #Open any video stream

options = {flag : 0, copy : False, track : False}

#change following IP address '192.168.1.xxx' with yours
server = NetGear(address = '192.168.1.xxx', port = '5454', protocol = 'tcp',  pattern = 0, receive_mode = False, logging = True, **options) #Define netgear server at your system IP address.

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
### B. Client End:

**Then open a terminal on the System-2(Client) and replace IP address with Server's IP address and execute the following python code and see the output:**

```python
# import libraries
from vidgear.gears import NetGear
import cv2

options = {flag : 0, copy : False, track : False}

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

&nbsp; 

## Parameters and Attributes: :wrench: 
1. **address** (_string_): sets the valid network address of the server/client. Network addresses unique identifiers across the network. Its default value of this parameter is based on the mode it is working, `localhost` for Send Mode and `*` for Receive Mode.

2. **port** (_string | list/tuple_): sets the valid network port of the server/client. A network port is a number that identifies one side of a connection between two devices on the network. It is used determine to which process or application a message should be delivered. 

   **:warning: In Multi-Server Mode**, a unique port number must be required for each connected server on the network, and a (list/tuple) of port addresses of each connected server is required at clients end at this parameter. See usage example [here](https://github.com/abhiTronix/vidgear/wiki/Multi-Server-Mode-for-NetGear-API)

3. **protocol** (_string_): sets the valid messaging protocol between server and client. A network protocol is a set of established rules that dictates how to format, transmit and receive data so computer network devices - from servers and routers to endpoints - can communicate regardless of the differences in their underlying infrastructures, designs or standards. **Supported protocol are: `'tcp', 'upd', 'pgm', 'inproc', 'ipc'`.** Its default value is `'tcp'`.

4. **pattern** (_int_): sets the supported messaging pattern(flow of communication) between server and client. Messaging patterns are the network-oriented architectural pattern that describes the flow of communication between interconnecting systems. NetGear provides access to ZeroMQ's pre-optimized sockets which enables you to take advantage of these patterns. Its default value is `0`(_i.e `zmq.PAIR`_). **The supported patterns are:**
   * **`0` _(zmq.PAIR)_:** In this pattern, the communication is bidirectional. There is no specific state stored within the socket. There can only be one connected peer. The server listens on a certain port and a client connects to it.
   * **`1` _(zmq.REQ/zmq.REP)_:** In this pattern, it employs `ZMQ REQ` sockets that can connect to many servers. The requests will be interleaved or distributed to both the servers. socket `zmq.REQ` will block send unless it has successfully received a reply back and socket `zmq.REP` will block on recv() unless it has received a request.
   * **`2` _(zmq.PUB,zmq.SUB)_:** Publish/Subscribe is another classic pattern where senders of messages, called _publishers_, do not program the messages to be sent directly to specific receivers, called _subscribers_. Messages are published without the knowledge of what or if any subscriber of that knowledge exists. A `ZMQ.SUB` can connect to multiple `ZMQ.PUB` (publishers). No single publisher overwhelms the subscriber. The messages from both publishers are interleaved. **Tip::bulb:** _This mode is best suited for Live Streaming._

5. **receive_mode** (_boolean_): set this flag to select the Netgear's Mode of operation. This basically activates `Receive Mode`(_if `True`_) and `Send Mode`(_if `False`_). Furthermore, `recv()` function will only work when this flag is enabled(_i.e. `Receive Mode`_) and `send()` function will only work when this flag is disabled(_i.e.`Send Mode`_). Its default value is `False`(_i.e. Send Mode is activated by default_).

6. ****options** (_dict_): can be used to pass parameters to NetGear API. This attribute provides the flexibility to manipulate ZeroMQ input parameters and NetGear API's internal properties directly. **The supported attributes for `**option` dictionary are as follows:**

      * **multiserver_mode**(_bool_): Activates exclusive [**Multi-Server Mode**](https://github.com/abhiTronix/vidgear/wiki/Multi-Server-Mode-for-NetGear-API) if it is set to `True`.

      * **filter**(_string_): In, [**Multi-Server Mode**](https://github.com/abhiTronix/vidgear/wiki/Multi-Server-Mode-for-NetGear-API), it sets a custom user-defined filter to allow only specific Server ports at the Clients-end. See its usage [here](https://github.com/abhiTronix/vidgear/wiki/Multi-Server-Mode-for-NetGear-API#parameters).

      * **secure_mode**(_integer_): This attribute activates and sets the [**Secure Mode**](https://github.com/abhiTronix/vidgear/wiki/Secure-Mode:-Authentication-&-Data-Encryption-in-NetGear-API) (_a.k.a ZMQ security Mechanism_). **Its possible values are:** `0`: _Grassland(no security)_ **&** `1`:_StoneHouse_ **&** `2`:_IronHouse_. See its usage [here](https://github.com/abhiTronix/vidgear/wiki/Secure-Mode:-Authentication-&-Data-Encryption-in-NetGear-API#usage) 

     * **custom_cert_location**(_string_): In [**Secure Mode**](https://github.com/abhiTronix/vidgear/wiki/Secure-Mode:-Authentication-&-Data-Encryption-in-NetGear-API), this attribute sets a custom user-defined location/path to directory to generate/store public+secret keypair/certificates. This will thereby creates a `.vidgear` folder(only if not available) at the given custom path and then use that directory for reading/writing new keypairs.

    * **overwrite_cert**(_bool_): In [**Secure Mode**](https://github.com/abhiTronix/vidgear/wiki/Secure-Mode:-Authentication-&-Data-Encryption-in-NetGear-API), This attribute sets whether to overwrite existing Public+Secret keypair/certificates for enhanced security. If `True` a new keypair will be generated during initialization

     * **flag**(_int_): It can be either `0` or `zmq.NOBLOCK`_( i.e. 1)_.
     * **copy**(_bool_): Should the message be received in a copying or non-copying manner? If False a Frame object is returned, if True a string copy of the message is returned.
     * **track**(_bool_): check if the message is tracked for notification that ZMQ has finished with it. (_ignored if copy=True_). **Tip:bulb::** More information can be found [here](https://pyzmq.readthedocs.io/en/latest/api/zmq.html)

7. **logging** (_boolean_): set this flag to `enable/disable` error logging essential for debugging. Its default value is `False`.