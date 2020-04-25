<h1 align="center">
  <img src="https://abhitronix.github.io/img/vidgear/vidgear logo.svg" alt="VidGear Logo" width="50%"/>
</h1>

# NetGear API 

> *NetGear is exclusively designed to transfer video frames synchronously and asynchronously between interconnecting systems over the network in real-time.*

NetGear implements a high-level wrapper around [PyZmQ](https://github.com/zeromq/pyzmq) python library that contains python bindings for [ZeroMQ](http://zeromq.org/) - a high-performance asynchronous distributed messaging library that provides a message queue, but unlike message-oriented middleware, its system can run without a dedicated message broker. 

NetGear also supports real-time [*Frame Compression capabilities*](https://github.com/abhiTronix/vidgear/wiki/Compression-in-NetGear-API#frame-encodingdecoding-compression-capabilities-for-netgear-api) for optimizing performance while sending the frames directly over the network, by encoding the frame before sending it and decoding it on the client's end automatically in real-time.

NetGear as of now seamlessly supports three ZeroMQ messaging patterns:

* [**`zmq.PAIR`**](https://learning-0mq-with-pyzmq.readthedocs.io/en/latest/pyzmq/patterns/pair.html) _(ZMQ Pair Pattern)_ 
* [**`zmq.REQ/zmq.REP`**](https://learning-0mq-with-pyzmq.readthedocs.io/en/latest/pyzmq/patterns/client_server.html) _(ZMQ Request/Reply Pattern)_
* [**`zmq.PUB/zmq.SUB`**](https://learning-0mq-with-pyzmq.readthedocs.io/en/latest/pyzmq/patterns/pubsub.html) _(ZMQ Publish/Subscribe Pattern)_

_whereas the supported protocol are: `tcp` and `ipc`_.

&nbsp;

&nbsp;


### Table of Contents:

* [**Modes of Operation**](#modes-of-operation)
  * [Primary Modes](#primary-modes)
  * [Exclusive Modes](#exclusive-modes)
* [**Important Information**](#important-information-bulb)
* [**Importing**](#importing)
* [**Usage**](#usage-hammer)
  * [Bare-Minimum Example](#1-bare-minimum-example)
* [**Advanced Usage**](#advanced-usage)
  * [Usage with other VidGear Gears](#usage-with-other-vidgear-gears)
  * [Usage with OpenCV Library](#usage-with-opencv-library)
* [**Parameters and Attributes**](#parameters-and-attributes-wrench)

&nbsp; 

&nbsp;

## Modes of Operation:

### Primary Modes: 

NetGear API primarily has two modes of operations:

:warning: _Remember, Only one of the following primary mode can be activated during Netgear API initialization, using [`receive_mode`](#parameters-and-attributes-wrench) boolean parameter._
  
* **Send Mode:** _which employs `send()` function to send video frames over the network in real-time. **Activate this mode by setting parameter `receive_mode = False`.**_
  
* **Receive Mode:** _which employs `recv()` function to receive frames, sent over the network with *Send Mode* in real-time. The mode sends back confirmation when the frame is received successfully in few patterns. **Activate this mode by setting parameter `receive_mode = True`.**_

### Exclusive Modes: 

In addition to these primary modes, NetGear API offers advanced *Exclusive Modes*, each for specific application:

* **Multi-Server Mode:** _In this exclusive mode, NetGear API **robustly handles multiple servers at once**, thereby providing seamless access to frames and unidirectional data transfer from multiple Sources/Servers/Devices across the network in real-time. Each new Server on the network can be identified on the client's end by using its unique port address. Also, it exhibits a feature where if all the connected servers on the network get disconnected, the client itself automatically exits to save resources. **You can learn about this mode [here ➶](https://github.com/abhiTronix/vidgear/wiki/Multi-Server-Mode-for-NetGear-API).**_

* **Bi-directional Mode:** _This exclusive mode **provides seamless support for bi-directional data transmission between between Server and Client along with video frames**. Using this mode, the user can now send or receive any data(of any datatype) between Server and Client easily along with video frames in real-time. **You can learn more about this mode [here ➶](https://github.com/abhiTronix/vidgear/wiki/Bidirectional-Mode%3A-Bidirectional-Data-Transfer-in-NetGear-API/).**_

* **Secure Mode:** _In this exclusive mode, NetGear API **provides easy access to powerful, smart & secure ZeroMQ's Security Layers** that enables strong encryption on data, and unbreakable authentication between the Server and Client with the help of custom certificates/keys that brings cheap, standardized privacy and authentication for distributed systems over the network. **You can learn more about this mode [here ➶](https://github.com/abhiTronix/vidgear/wiki/Secure-Mode:-Authentication-&-Data-Encryption-in-NetGear-API#secure-mode-authentication--data-encryption-in-netgear-api).**_

&nbsp; 

&nbsp; 

---
### Important Information: :bulb:  

* *When compiling/installing pyzmq with pip on Linux, it is generally recommended that zeromq binaries to be installed separately, via `homebrew, apt, yum, etc.` as follows:*

  ```shell
   # Debian-based
   sudo apt-get install libzmq3-dev
    
   # RHEL-based
   sudo yum install libzmq3-devel

   # OSX-based
   brew install zeromq
  ````

  :warning: *If this is not available, pyzmq will try to build `libzmq` as a Python Extension, though this is not guaranteed to work.*

* *It is advised to enable logging (`logging = True`) on the first run, to easily identify any runtime errors.*

* *Kindly go through each given [Usage Examples](#usage-hammer) thoroughly before using NetGear API. Incorrect settings/parameters may result in multiple errors or no output at all.*

* _Remember, if you terminate Server end manually, the Client will automatically exit itself to save resources._

* *Only either of two functions (i.e. `send()` and `recv()`) can be accessed at any given instance based on activated [primary mode](#primary-modes) during NetGear Initialization. If you trying to access any of the given functions in a non-valid mode (_for e.g using `send()` function in Receive Mode_), it will instantly result in `ValueError`!*

* _Remember to check if settings/parameter at Server(s) end matches with settings at Client end(except `receive_mode` boolean parameter) and vice-versa._
---

&nbsp; 

&nbsp; 

## Importing:

You can easily import NetGear as follows:

```python
from vidgear.gears import NetGear
```

&nbsp; 

&nbsp; 

# Usage :hammer:

## Bare-Minimum Example:

### A. Server End:(Bare-Minimum Example)

Open your favorite terminal and execute the following python code:

**Tip :bulb: :** _You can end streaming anytime by pressing **`[Ctrl+C]`/`[⌘+C]`** on your keyboard!_ 

```python
# import required libraries
from vidgear.gears import VideoGear
from vidgear.gears import NetGear

# open any valid video stream(for e.g `test.mp4` file)
stream = VideoGear(source='test.mp4').start()

#Define Netgear Server with default parameters
server = NetGear() 

# loop over until KeyBoard Interrupted
while True:

  try: 

     # read frames from stream
    frame = stream.read()

    # check for frame if Nonetype
    if frame is None:
        break

    # {do something with the frame here}

    # send frame to server
    server.send(frame)
  
  except KeyboardInterrupt:
    break

# safely close video stream
stream.stop()

# safely close server
server.close()
```

### B. Client End:(Bare-Minimum example)

Then open another terminal on the same system and execute the following python code and see the output:

```python
# import required libraries
from vidgear.gears import NetGear
import cv2


#define Netgear Client with `receive_mode = True` and default parameter
client = NetGear(receive_mode = True)

# loop over
while True:

    # receive frames from network
    frame = client.recv()

    # check for received frame if Nonetype
    if frame is None:
        break


    # {do something with the frame here}


    # Show output window
    cv2.imshow("Output Frame", frame)

    # check for 'q' key if pressed
    key = cv2.waitKey(1) & 0xFF
    if key == ord("q"):
        break

# close output window
cv2.destroyAllWindows()

# safely close client
client.close()
```

&nbsp; 

&nbsp; 

# Advanced Usage

## Usage with other VidGear Gears:

> NetGear can be used in conjunction with any other Gear effortlessly. 

### A. Client's End:

Open a terminal on the System _(a Client, where you want to display the frames received from the Server)_ and execute the following python code: 

:bulb: _Remember to note the IP-address of this system(required at Server's end) by executing the command: `hostname -I` in your terminal and also replace it in the following code._

```python
# import required libraries
from vidgear.gears import NetGear
import cv2

# define tweak flags
options = {'flag' : 0, 'copy' : False, 'track' : False}

# Define Netgear Client at given IP address and define parameters (!!! change following IP address '192.168.x.xxx' with yours !!!)
client = NetGear(address = '192.168.x.xxx', port = '5454', protocol = 'tcp',  pattern = 1, receive_mode = True, logging = True, **options)

# loop over
while True:

    # receive frames from network
    frame = client.recv()

    # check for received frame if Nonetype
    if frame is None:
        break


    # {do something with the frame here}


    # Show output window
    cv2.imshow("Output Frame", frame)

    # check for 'q' key if pressed
    key = cv2.waitKey(1) & 0xFF
    if key == ord("q"):
        break

# close output window
cv2.destroyAllWindows()

# safely close client
client.close()
```

### B. Server End:

Now, Open the terminal on another System _(a Server, with a webcam connected to it)_ and execute the following python code:

:warning: _Remember to replace the IP address in the following code with Client's IP address copied earlier_

**Tip :bulb: :** _You can end streaming anytime by pressing **`[Ctrl+C]`/`[⌘+C]`** on your keyboard!_  

```python
# import required libraries
from vidgear.gears import VideoGear
from vidgear.gears import NetGear

# define tweak flags
options = {'flag' : 0, 'copy' : False, 'track' : False}

# Open live video stream on webcam at first index(i.e. 0) device
stream = VideoGear(source=0).start()

# Define Netgear server at given IP address and define parameters (!!! change following IP address '192.168.x.xxx' with client's IP address !!!)
server = NetGear(address = '192.168.x.xxx', port = '5454', protocol = 'tcp',  pattern = 1, receive_mode = False, logging = True, **options) #

# loop over until KeyBoard Interrupted
while True:

  try: 

    # read frames from stream
    frame = stream.read()

    # check for frame if Nonetype
    if frame is None:
        break

    # {do something with the frame here}

    # send frame to server
    server.send(frame)
  
  except KeyboardInterrupt:
    break

# safely close video stream
stream.stop()

# safely close server
server.close()
```
&nbsp; 

## Usage with OpenCV Library:

> You can easily use NetGear directly with any Video Processing library(_For e.g OpenCV itself_).

### A. Client's End:

Open a terminal on the System _(a Client, where you want to display the frames received from the Server)_ and execute the following python code: 

:bulb: _Remember to note the IP-address of this system(required at Server's end) by executing the command: `hostname -I` in your terminal and also replace it in the following code._


```python
# import required libraries
from vidgear.gears import NetGear
import cv2

# define tweak flags
options = {'flag' : 0, 'copy' : False, 'track' : False}

# Define Netgear Client at given IP address and define parameters (!!! change following IP address '192.168.x.xxx' with yours !!!)
client = NetGear(address = '192.168.x.xxx', port = '5454', protocol = 'tcp',  pattern = 0, receive_mode = True, logging = True, **options)

# loop over
while True:

    # receive frames from network
    frame = client.recv()

    # check for received frame if Nonetype
    if frame is None:
        break


    # {do something with the received frame here}


    # Show output window
    cv2.imshow("Output Frame", frame)

    # check for 'q' key if pressed
    key = cv2.waitKey(1) & 0xFF
    if key == ord("q"):
        break

# close output window
cv2.destroyAllWindows()

# safely close client
client.close()
```

### B. Server End:

Now, Open the terminal on another System _(a Server, with a webcam connected to it)_ and execute the following python code:

:warning: _Remember to replace the IP address in the following code with Client's IP address copied earlier_

**Tip :bulb: :** _You can end streaming anytime by pressing **`[Ctrl+C]`/`[⌘+C]`** on your keyboard!_  

```python
# import required libraries
from vidgear.gears import NetGear
import cv2

# Open suitable video stream, such as webcam on first index(i.e. 0)
stream = cv2.VideoCapture(0) 

# define tweak flags
options = {'flag' : 0, 'copy' : False, 'track' : False}

# Define Netgear Client at given IP address and define parameters (!!! change following IP address '192.168.x.xxx' with yours !!!)
client = NetGear(address = '192.168.x.xxx', port = '5454', protocol = 'tcp',  pattern = 0, receive_mode = True, logging = True, **options)

# loop over until KeyBoard Interrupted
while True:

  try: 

    # read frames from stream
    (grabbed, frame) = stream.read()

    # check for frame if not grabbed
    if not grabbed:
      break

    # {do something with the frame here}

    # send frame to server
    server.send(frame)
  
  except KeyboardInterrupt:
    break

# safely close video stream
stream.release()

# safely close server
server.close()
```

&nbsp; 

&nbsp; 

## Parameters and Attributes: :wrench: 

* **`address`** (_string_) : sets the valid Network Address of the Server/Client, which unique identifiers to identify devices across the network. Its default value is based on the selected [primary mode](#primary-modes), _i.e `'localhost'` for Send Mode and `'*'` for Receive Mode._

* **`port`** (_string | list/tuple_) : sets the valid Network Port of the Server/Client. A network port is a number that identifies one side of a connection between two devices on the network and is used determine to which process or application a message should be delivered.
Its default value is `'5555'`.

  :warning: _In [**Multi-Server Mode**](https://github.com/abhiTronix/vidgear/wiki/Multi-Server-Mode-for-NetGear-API), a unique port number **MUST** be assigned for each connected Server on the network using this parameter, and the (list/tuple) of all connected port addresses **MUST** be assigned at the Client-end using this same parameter. See its complete usage example [here ➶](https://github.com/abhiTronix/vidgear/wiki/Multi-Server-Mode-for-NetGear-API#1-multi-server-mode-implementation-using-opencv-with-netgear-api)._

* **`protocol`** (_string_) : sets the valid Messaging Protocol between the Server and Client. A network protocol is a set of established rules that dictates how to format, transmit and receive data so different can communicate regardless of the differences in their underlying infrastructures, designs or standards. Supported protocol are: `'tcp'` and `'ipc'`. Its default value is `'tcp'`.

* **`pattern`** (_int_) : sets the supported Messaging Pattern _(flow of communication)_ between the Server and Client. Messaging patterns are the network-oriented architectural pattern that describes the flow of communication between interconnecting systems. NetGear provides access to ZeroMQ's pre-optimized sockets which enables you to take advantage of these patterns. Its default value is `0`(_i.e `zmq.PAIR`_). **The supported patterns are:**

  * **`0` (_.i.e. zmq.PAIR_):** (PAIR) In this pattern, the communication is bidirectional. There is no specific state stored within the socket. There can only be one connected peer. The server listens on a certain port and a client connects to it.
  * **`1` (_.i.e. zmq.REQ/zmq.REP_):** (Request/Reply) In this pattern, it employs `ZMQ REQ` sockets that can connect to many servers. The requests will be interleaved or distributed to both the servers. socket `zmq.REQ` will block send unless it has successfully received a reply back and socket `zmq.REP` will block on recv() unless it has received a request.
  * **`2` (_.i.e. zmq.PUB/zmq.SUB_):** (Publish/Subscribe) is another classic pattern where senders of messages, called _publishers_, do not program the messages to be sent directly to specific receivers, called _subscribers_. Messages are published without the knowledge of what or if any subscriber of that knowledge exists. A `ZMQ.SUB` can connect to multiple `ZMQ.PUB` (publishers). No single publisher overwhelms the subscriber. The messages from both publishers are interleaved.

* **`receive_mode`** (_boolean_) : this parameter selects the Netgear's [Primary Mode](#primary-modes) of operation. Basically, this parameter activates **Receive Mode**(_if `True`_) and **Send Mode**(_if `False`_). Its default value is `False`(_i.e. Send Mode is activated by default_).

* **`**options`** (_dict_) : provides the flexibility to tweak NetGear's internal parameters and properties of PyZMQ API directly. The supported attributes for this dictionary parameter are as follows:

  * #### NetGear's Internal Parameters:

    * **`multiserver_mode`** (_boolean_) : This attribute activates the Exclusive [**Multi-Server Mode**](https://github.com/abhiTronix/vidgear/wiki/Multi-Server-Mode-for-NetGear-API) if it is enabled(`True`). **Learn more about it [here ➶](https://github.com/abhiTronix/vidgear/wiki/Multi-Server-Mode-for-NetGear-API#parameters)**.

    * **`filter`** (_string_) : In **Multi-Server Mode**, this attribute assigns a _Custom Filter_ to allow only specific Server ports at the Clients-end. **Learn more about it [here ➶](https://github.com/abhiTronix/vidgear/wiki/Multi-Server-Mode-for-NetGear-API#parameters)**.

    * **`secure_mode`** (_integer_) : This attribute activates and sets the Exclusive [**Secure Mode**](https://github.com/abhiTronix/vidgear/wiki/Secure-Mode:-Authentication-&-Data-Encryption-in-NetGear-API) (_a.k.a ZMQ security Mechanism_). Its possible values are: `0`_(i.e. Grassland(no security))_ **&** `1`_(i.e. StoneHouse)_ **&** `2`_(i.e. IronHouse)_. **Learn more about it [here ➶](https://github.com/abhiTronix/vidgear/wiki/Secure-Mode:-Authentication-&-Data-Encryption-in-NetGear-API#parameters)**.

    * **`custom_cert_location`** (_string_) : In **Secure Mode**, this attribute sets a custom location/path to directory to generate/store Public+Secret Keypair/Certificates necessary for encryption. **Learn more about it [here ➶](https://github.com/abhiTronix/vidgear/wiki/Secure-Mode:-Authentication-&-Data-Encryption-in-NetGear-API#parameters)**.

    * **`overwrite_cert`** (_boolean_) : **[For Server's End only]** In **Secure Mode**, this attribute decides whether to overwrite existing Public+Secret Keypair/Certificates or not, at the Server-end. **Learn more about it [here ➶](https://github.com/abhiTronix/vidgear/wiki/Secure-Mode:-Authentication-&-Data-Encryption-in-NetGear-API#parameters)**.

    * **`bidectional_mode`** (_boolean_) : This attribute activates the [**Bi-directional Mode**](https://github.com/abhiTronix/vidgear/wiki/Bidirectional-Mode:-Bidirectional-Data-Transfer-in-NetGear-API#bi-directional-mode-bidirectional-data-transfer-in-netgear-api) for bi-directional data transmission. **Learn more about it [here ➶](https://github.com/abhiTronix/vidgear/wiki/Bidirectional-Mode:-Bidirectional-Data-Transfer-in-NetGear-API#attributes--parameters)**.

    * **`compression_format`**(_string_): **[For Server's End only]** This attribute activates compression with selected encoding format at the server's end only. The possible values are `.jpg`, `.png`, `.bmp`. **Learn more about it [here ➶](https://github.com/abhiTronix/vidgear/wiki/Compression-in-NetGear-API#parameters)**

    * **`compression_param`**(_int & list/tuple_): This attribute allow us to pass different Format-specific [encoding parameters _(such as  compression quality)_](https://docs.opencv.org/3.4/d4/da8/group__imgcodecs.html#ga461f9ac09887e47797a54567df3b8b63) and [decoding flags](https://docs.opencv.org/3.4/d4/da8/group__imgcodecs.html#ga26a67788faa58ade337f8d28ba0eb19e). **:bulb: More information and usage example can be found [here ➶](https://github.com/abhiTronix/vidgear/wiki/Compression-in-NetGear-API#parameters)**

    * **`force_terminate`** (_boolean_) : this optional attribute enables force Server-side termination when network is too slow to respond. User can use this attribute at the Server-end to enable force socket termination, if the Client getting frozen on termination due to very significant latency in the network. **Its usage is as follows:**

      ```python
      options = {'force_terminate':True} #activates Server-side force termination
      ```
      :warning: _`force_terminate` parameter is disabled for local servers._

  * #### PyZMQ API parameters:

    **Tip :bulb: :** _More information about these parameter can be found [here ➶](https://pyzmq.readthedocs.io/en/latest/api/zmq.html)_.
     
    * **`flag`**(_int_): It can be either `0` or `zmq.NOBLOCK`_( i.e. 1)_.
    * **`copy`**(_bool_): Should the message be received in a copying or non-copying manner? If `False` a Frame object is returned, if `True` a string copy of the message is returned.
    * **`track`**(_bool_): check if the message is tracked for notification that ZMQ has finished with it. (_ignored if copy=True_).

* **`logging`** (_boolean_) : set this flag to `enable/disable` logging, essential for debugging. Its default value is `False`.

&nbsp; 
