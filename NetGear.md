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
stream.stop()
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

&nbsp; 

## 2. Advanced Usage: (flexible parameter control)

## Usage with VidGear Classes:

### A. Server End:
Open the terminal on System-1 (Server) and execute the following python code. **Also, remember to write down the IP-address of Server by executing the command: '`hostname -I`' and replace it in the following code:**   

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
stream.stop()
# safely close server
writer.close()
```
### B. Client End:

**Then open a terminal on the System-2(Client) and replace the IP address with Server's IP address and execute the following python code and see the output:**

```python
# import libraries
from vidgear.gears import NetGear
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
&nbsp; 

## Usage with OpenCV Library:

### A. Server End:
Open the terminal on System-1 (Server) and execute the following python code. **Also, remember to write down the IP-address of Server by executing the command: '`hostname -I`' and replace it in the following code:**   

```python
# import libraries
from vidgear.gears import NetGear

stream = cv2.VideoCapture('test.mp4') #Open any video stream

options = {flag = '0', copy = False, track = False}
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
writer.close()
```
### B. Client End:

**Then open a terminal on the System-2(Client) and replace IP address with Server's IP address and execute the following python code and see the output:**

```python
# import libraries
from vidgear.gears import NetGear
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

&nbsp; 

## Parameters and Attributes: :wrench: 
1. **address** (_string_): sets the valid network address of the server/client. Network addresses unique identifiers across the network. Its default value of this parameter is based on mode it is working, 'localhost' for Send Mode and `*` for Receive Mode.

2. **port** (_string_): sets the valid network port of the server/client. A network port is a number that identifies one sid of a connection between two devices on network. It is used determine to which process or application a message should be delivered. Its default value is `5555`.

3. **protocol** (_string_): sets the valid messaging protocol between server and client. A network protocol is a set of established rules that dictates how to format, transmit and receive data so computer network devices - from servers and routers to endpoints - can communicate regardless of the differences in their underlying infrastructures, designs or standards. **Supported protocol are: `'tcp', 'upd', 'pgm', 'inproc', 'ipc'`.** Its default value is `'tcp'`.

4. **pattern** (_int_): sets the supported messaging pattern(flow of communication) between server and client. Messaging patterns are network oriented architectural pattern that describes the flow of communication between interconnecting systems.vidgear provides access to ZeroMQ's pre-optimized sockets which enables you to take advantage of these patterns. Its default value is `0`(_i.e `zmq.PAIR`_). **The supported patterns are:**
   * **`0` (zmq.PAIR)**: In this pattern, the communication is bidirectional. There is no specific state stored within the socket. There can only be one connected peer. The server listens on a certain port and a client connects to it.
   * **`1` (zmq.REQ/zmq.REP)**: In this pattern, it employs `ZMQ REQ` sockets that can connect to many servers. The requests will be interleaved or distributed to both the servers. socket `zmq.REQ` will block send unless it has successfully received a reply back and socket `zmq.REP` will block on recv unless it has received a request. 

5. **receive_mode** (_boolean_): set this flag to select the Netgear's Mode of operation. This basically activates `Receive Mode`(_if `True`_) and `Send Mode`(_if `False`_). Furthermore, `recv()` function will only work when this flag is enabled(_i.e. `Receive Mode`_) and `send()` function will only work when this flag is disabled(_i.e.`Send Mode`_). Its default value is `False`(_i.e. Send Mode is activated by default_).

6. ****options** (_dict_): can be used to pass parameters to NetGear Class. This attribute provides the flexibility to manipulate ZeroMQ input parameters directly. **The supported attributes for `**option` dictionary are as follows:**
      * **flag(_string_):** 0 or NOBLOCK.
      * **copy(_bool_):** Should the message be received in a copying or non-copying manner? If False a Frame object is returned, if True a string copy of the message is returned.
      * **track(_bool_):** Should the message be tracked for notification that ZMQ has finished with it? (ignored if copy=True)

     **Tip:bulb::** More information can be found [here](https://pyzmq.readthedocs.io/en/latest/api/zmq.html)

7. **logging** (boolean): set this flag to `enable/disable` error logging essential for debugging. Its default value is `False`.