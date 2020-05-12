<h1 align="center">
  <img src="https://abhitronix.github.io/img/vidgear/vidgear logo.svg" alt="VidGear Logo" width="50%"/>
</h1>

# Bi-directional Mode: Bi-directional Data Transfer in NetGear API

> _Bi-directional Mode provides seamless support for bidirectional data transmission between receiver(client) and sender(server) along with Video frames, through various synchronous messaging patterns such as `zmq.PAIR` (ZMQ Pair Pattern) & `zmq.REQ/zmq.REP` (ZMQ Request/Reply Pattern)._

### Bi-directional Data Transfer

In Bi-directional Mode, the data is transferred bi-directionally data by implementing real-time forward and reverse communication between Server's and Client's end in NetGear API. This can be visualized as follows:

<h3 align="center">
  <img src="https://raw.githubusercontent.com/abhiTronix/Imbakup/master/Images/bidir.png" alt="Bi-directional Mode" width="80%"/>
</h3>

In this mode, We will utilize `send()` function at Server's end for sending data through its `message` parameter to Client and `recv()` function's `return_data` parameter at Client's end to return data back to Server, all while transferring frames in real-time.

This feature can be easily activated in NetGear through `'bidirectional_mode'` boolean attribute of its [`**option`](netgear#parameters-and-attributes-wrench) dictionary parameter, during its initialization.

&nbsp;

&nbsp;

### Table of Contents

* [**Key Features**](#key-features)
* [**Important Information**](#important-information-warning)
* [**Attributes and Parameters**](#attributes-and-parameters)
  * [Attributes](#attributes)
  * [Parameters](#parameters)
* [**Usage**](#usage-hammer)
  * [Bare-Minimum example](#bare-minimum-example)
* [**Advanced Usage**](#advanced-usage)
  * [Bi-Directional Mode with Custom IP Address](#bi-directional-mode-with-custom-ip-address)
  * [Bi-directional Mode - Bidirectional frames transfer](#bi-directional-mode---bidirectional-frames-transfer)

&nbsp;

&nbsp;

### Key Features:

* _enables seamless bi-directional data transmission._

* _Support for `zmq.PAIR` & `zmq.REQ/zmq.REP` messaging patterns only._

* _Support for sending data of any datatype._

* _Minimum hassle and extremely easy to enable and use._


&nbsp;

&nbsp;

---
### Important Information :warning:

* _In Bi-directional Mode, `zmq.PAIR`(ZMQ Pair) & `zmq.REQ/zmq.REP`(ZMQ Request/Reply) are only supported messaging patterns. Accessing this mode with any other messaging pattern will instantly result in `ValueError`._

* _[Multi-Server mode](https://github.com/abhiTronix/vidgear/wiki/Multi-Server-Mode-for-NetGear-API) is NOT supported due to incompatibility. If both modes enabled at the same time then this Mode will be DISABLED automatically._

* _Bi-directional Mode may lead to additional LATENCY depending upon the size/amount of the data being transfer bidirectionally. User discretion is advised._
---

&nbsp;

&nbsp;

## Attributes & Parameters:

### Attributes:

To enable Bi-directional Mode, NetGear API provide following attribute for its [`**option`](netgear#parameters-and-attributes-wrench) dictionary parameter:

* **`bidirectional_mode`** (_bool_): This attribute enables Bi-directional Mode for bi-directional data transmission. Its usage is as follows:
  
  ```python
  options = {'bidirectional_mode':True} #activates Bi-directional Mode
  ```


### Parameters:

To send data bidirectionally, NetGear API provides two exclusive parameters as follows:

* `message`: **[For Server-end only]** enables us to send data(_of any datatype_) directly through `send()` function at Server's end. 

* `return_data`: **[For Client-end only]** enables us to send data(_of any datatype_) back directly through `recv()` function at Client's end.

:bulb: _Remember you can send any type of data of any datatype for example, `dict, list, tuple, string, int etc` in this mode!_



&nbsp;

&nbsp;

# Usage:

&nbsp;

## Bare-Minimum example

:bulb: _For the sake of simplicity, we will be utilizing a simple text(_string_) as data in this bare minimum example. **But remember that we can send any data of any valid datatypes(_such as list, dict etc._) bidirectionally using Bi-directional mode !**_


### A. Server End:(Bare-Minimum Example)

Open your favorite terminal and execute the following python code:

**Tip :bulb: :** _You can end streaming anytime by pressing **`[Ctrl+C]`/`[⌘+C]`** on your keyboard!_ 

```python
# import required libraries
from vidgear.gears import VideoGear
from vidgear.gears import NetGear

# open any valid video stream(for e.g `test.mp4` file)
stream = VideoGear(source='test.mp4').start()

# activate bidirectional mode
options = {'bidirectional_mode': True} 

#Define Netgear Server with defined parameters
server = NetGear(pattern = 1, logging = True, **options) 

# loop over until KeyBoard Interrupted
while True:

  try: 

     # read frames from stream
    frame = stream.read()

    # check for frame if Nonetype
    if frame is None:
        break

    # {do something with the frame here}

    # prepare data to be sent(a simple text in our case)
    target_data = 'Hello, I am a Server.'

    # send frame & data and also receive data from Client
    recv_data = server.send(frame, message = target_data)

    # print data just received from Client
    if not(recv_data is None): 
      print(recv_data)
  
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

# activate bidirectional mode
options = {'bidirectional_mode': True} 

#define Netgear Client with `receive_mode = True` and defined parameter
client = NetGear(receive_mode = True, pattern = 1, logging = True, **options)

# loop over
while True:

    #prepare data to be sent
    target_data = "Hi, I am a Client here."

    # receive data from server and also send our data
    data = client.recv(return_data = target_data)

    # check for data if None
    if data is None:
        break

    # extract server_data & frame from data
    server_data, frame = data

    # again check for frame if None
    if frame is None:
        break

    # {do something with the extracted frame and data here}

    # lets print extracted server data
    if not(server_data is None): 
        print(server_data)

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

&nbsp; 

## Bi-Directional Mode with Custom IP Address


In this example, we will be sending data bi-directionally along with frames between Server-end and Client-end using Bi-Directional mode in NetGear API. The *Client will be a common PC/Laptop System(to visualize frames received)*  whereas _Raspberry Pi with a Camera Module attached for capturing frames will act as our **Server**_. Both these devices/systems are interconnected on the same network and identified with different IP addresses.


### A. Client's End:

Open a terminal on the System _(a Client, where you want to display the frames received from the Server)_ and execute the following python code: 

:bulb: _Remember to note the IP-address of this system(required at Server's end) by executing the command: `hostname -I` in your terminal and also replace it in the following code._

```python
# import required libraries
from vidgear.gears import NetGear
import cv2

# activate bidirectional mode
options = {'bidirectional_mode': True} 

# Define Netgear Client at given IP address and define parameters (!!! change following IP address '192.168.x.xxx' with yours !!!)
client = NetGear(address = '192.168.x.xxx', port = '5454', protocol = 'tcp',  pattern = 1, receive_mode = True, logging = True, **options)

# loop over
while True:

    #prepare data to be sent
    target_data = "Hi, I am a Client here."

    # receive data from server and also send our data
    data = client.recv(return_data = target_data)

    # check for data if None
    if data is None:
        break

    # extract server_data & frame from data
    server_data, frame = data

    # again check for frame if None
    if frame is None:
        break

    # {do something with the extracted frame and data here}

    # lets print recieved server data
    if not(server_data is None): 
        print(server_data)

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

Now, Open the terminal on another System _(a Server, a Raspberry Pi with Camera Module)_ and execute the following python code:

:warning: _Remember to replace the IP address in the following code with Client's IP address copied earlier_

**Tip :bulb: :** _You can end streaming anytime by pressing **`[Ctrl+C]`/`[⌘+C]`** on your keyboard!_  

```python
# import required libraries
from vidgear.gears import VideoGear
from vidgear.gears import PiGear

# add various Picamera tweak parameters to dictionary
options = {"hflip": True, "exposure_mode": "auto", "iso": 800, "exposure_compensation": 15, "awb_mode": "horizon", "sensor_mode": 0}

# open pi video stream with defined parameters
stream = PiGear(resolution=(640, 480), framerate=60, logging=True, **options).start() 

# activate bidirectional mode
options = {'bidirectional_mode': True} 

# Define Netgear server at given IP address and define parameters (!!! change following IP address '192.168.x.xxx' with client's IP address !!!)
server = NetGear(address = '192.168.x.xxx', port = '5454', protocol = 'tcp',  pattern = 1, logging = True, **options) #

# loop over until KeyBoard Interrupted
while True:

  try: 

     # read frames from stream
    frame = stream.read()

    # check for frame if Nonetype
    if frame is None:
        break

    # {do something with the frame here}

    # prepare data to be sent(a simple text in our case)
    target_data = 'Hello, I am a Server.'

    # send frame & data and also receive data from Client
    recv_data = server.send(frame, message = target_data)

    # print data just received from Client
    if not(recv_data is None): 
      print(recv_data)
  
  except KeyboardInterrupt:
    break

# safely close video stream
stream.stop()

# safely close server
server.close()
```

&nbsp; 

&nbsp; 

## Bi-directional Mode - Bidirectional frames transfer

---

### Warning :warning:
This feature is only available in development branch. Kindly clone and thereby install it as follows:

```sh
  $ git clone https://github.com/abhiTronix/vidgear.git
  $ cd vidgear
  $ git checkout development
  $ pip install .[asyncio]           # installs all required dependencies including asyncio 
```
---

In this example we will be sending Video frames _(3D numpy arrays)_ of the **same videostream** bidirectionally, for testing its real-time performance. This feature is ideal for applications like real-time video chatting with NetGear. 


### A. Server End:(Bare-Minimum Example)

Open your favourite terminal and execute the following python code:

**Tip :bulb: :** _You can end streaming anytime by pressing **`[Ctrl+C]`/`[⌘+C]`** on your keyboard!_ 

```python
# import required libraries
from vidgear.gears import VideoGear
from vidgear.gears import NetGear
from vidgear.gears.helper import reducer
import numpy as np
import cv2

# open any valid video stream(for e.g `test.mp4` file)
stream = VideoGear(source='test.mp4').start()

# activate bidirectional mode
options = {'bidirectional_mode': True} 

#Define Netgear Server with defined parameters
server = NetGear(pattern = 1, logging = True, **options) 

# loop over until KeyBoard Interrupted
while True:

  try: 

     # read frames from stream
    frame = stream.read()

    # check for frame if Nonetype
    if frame is None:
        break

    #reducer frames size if you want more performance otherwise comment this line
    frame = reducer(frame, percentage = 40) #reduce frame by 40%

    # {do something with the frame here}

    # prepare data to be sent(a simple text in our case)
    target_data = 'Hello, I am a Server.'

    # send frame & data and also receive data from Client
    recv_data = server.send(frame, message = target_data)

    # check data just received from Client is of numpy datatype
    if not(recv_data is None) and isinstance(recv_data, np.ndarray): 

      # {do something with received numpy array here}

      # Let's show it on output window
      cv2.imshow("Received Frame", recv_data)
      key = cv2.waitKey(1) & 0xFF
  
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
from vidgear.gears import VideoGear
from vidgear.gears.helper import reducer
import cv2

# activate bidirectional mode
options = {'bidirectional_mode': True} 

# again open the same video stream
stream = VideoGear(source='test.mp4').start()

#define Netgear Client with `receive_mode = True` and defined parameter
client = NetGear(receive_mode = True, pattern = 1, logging = True, **options)

# loop over
while True:

     # read frames from stream
    frame = stream.read()

    # check for frame if Nonetype
    if frame is None:
        break

    #reducer frames size if you want more performance otherwise comment this line
    frame = reducer(frame, percentage = 40) #reduce frame by 40%

    # receive data from server and also send our data
    data = client.recv(return_data = frame)

    # check for data if None
    if data is None:
        break

    # extract server_data & frame from data
    server_data, frame = data

    # again check for frame if None
    if frame is None:
        break

    # {do something with the extracted frame and data here}

    # lets print extracted server data
    if not(server_data is None): 
        print(server_data)

    # Show output window
    cv2.imshow("Output Frame", frame)

    # check for 'q' key if pressed
    key = cv2.waitKey(1) & 0xFF
    if key == ord("q"):
        break

# close output window
cv2.destroyAllWindows()

# safely close video stream
stream.stop()

# safely close client
client.close()
```

&nbsp; 