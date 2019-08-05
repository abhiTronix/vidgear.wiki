<h1 align="center">
  <img src="https://abhitronix.github.io/img/vidgear/vidgear logo.svg" alt="VidGear Logo" width="50%"/>
</h1>

# Multi-Server Mode for NetGear API 

_This mode is exclusive designed NetGear API for robustly handles Multiple Servers at once through exclusive Publish/Subscribe (`zmq.PUB/zmq.SUB`) messaging pattern thereby providing access to seamless Live Streams across the various device in a network at the same time._ This mode can be easily be activated through `multiserver_mode` boolean attribute of the [**option](netgear#parameters-and-attributes-wrench) dictionary parameter of Netgear API during initialization.

### Key Points
* Enables Multiple Servers messaging support with single client.
* Employs non-blocking Publish/Subscribe messaging pattern only.
* Each new Server on the network can be identified on the single Client's end by using its **unique port address**.
* API actively tracks current state of each connected Server. 
* If all the connected servers on the network get disconnected, the client itself automatically exits to save resources. 

&nbsp;

---

### Important :warning:

* **In Multi-Server Mode:**
    * _A unique [`port`](netgear#parameters-and-attributes-wrench) address MUST be assigned to each Server on the network. **NOT a single port address must match!**_
    * _A list/tuple of [`port`](netgear#parameters-and-attributes-wrench) addresses of each connected Server must be provided at Client's end._
    * _The network IP [`address`](netgear#parameters-and-attributes-wrench) value of each Server MUST exactly match the Client._ 
    * _If all the connected servers on the network get disconnected, the Client itself automatically exits to save resources._
* **This feature as of now only available with the [`testing`](https://github.com/abhiTronix/vidgear/tree/testing) branch only!**
---

&nbsp;

## Parameters:

To manipulate this exclusive Multi-Server Mode, NetGear API currently provide following attribute of the [**option](netgear#parameters-and-attributes-wrench) dictionary parameters:

* `multiserver_mode(bool)`: This attribute activates Multi-Server Mode if it is set to `True`. It usage is as follows:
  ```python
  options = {multiserver_mode:True} #activates Multi-Server Mode
  ```

* `filter(string)`: A custom user-defined filter to allow only specific Server port at the Clients-End in Multi-Server Mode. Therefore only Server port for certain signature/value will be allowed to send data to the client.  It usage is as follows:
  ```python
  options = {multiserver_mode:True, filter:'5565'} #activate Multi-Server Mode and set filter to allow data from port 5565 only
  ```

&nbsp;

# Usage:

### Important::bulb:

* _In this example, we will capture live frames from Multiple Systems(a.k.a Servers) with a webcam and then pipe them over the network to another system(a.k.a Client) at same time with insignificant latency. These frames will be transfer through NetGear API using its Multi-Server Mode through Publisher/Subscriber Messaging pattern._ 

* _For sake of simplicity, **We will use only two unique Servers, but number of these Servers can be extended to several 100s depending upon your requirements.** All of these Servers will be transferring frames to a distant Single Client that will display it as a montage(multiple frames concatenated together)._

* _If all the connected servers on the network get disconnected, the Client itself automatically exits too._

&nbsp;

### Output:
**The resulting Output video at Client's will look something like this:**

&nbsp;

## A. Implementation using OpenCV with NetGear API:

### Client's Code:


### Server-1 Code:

Open your favorite terminal on System-1 and execute the following python code, where input frames captured from a webcam with OpenCV library:

```python
# import libraries
from vidgear.gears import VideoGear
from vidgear.gears import NetGear

stream = VideoGear(source=0).start() #Open any video stream
server = NetGear(address=191.168.x.x, port=(5567, 5568) pattern=2) #Define netgear server with default settings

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


