<h1 align="center">
  <img src="https://abhitronix.github.io/img/vidgear/vidgear logo.svg" alt="VidGear Logo" width="50%"/>
</h1>

# Secure Mode: Authentication & Data Encryption in NetGear API

**Secure Mode** _provides easy access to powerful, smart & secure ZeroMQ's Security Layers in NetGear API that enables strong encryption on data, and (_as far as we know_) unbreakable authentication between the Server and the Client with the help of custom certificates/keys and brings cheap, standardized privacy and authentication for distributed systems over the network. It uses a new wire protocol, [**ZMTP 3.0**](http://zmtp.org/), that adds a security handshake to all ZeroMQ connections and a new security protocol, [**CurveZMQ**](http://curvezmq.org/), that implements "perfect forward security" between two ZeroMQ peers over a TCP connection. **This mode can be easily activated through `'secure_mode'` integer attribute in [**option](netgear#parameters-and-attributes-wrench) dictionary parameter of the Netgear API during its initialization. Its possible values are:** `0`: Grassland(no security), `1`: StoneHouse, `2`: IronHouse_


&nbsp;

### This mode supports the two most powerful ZMQ security layers:

* **Stonehouse:** which switches to the [**_CURVE_**](http://curvezmq.org/) security protocol, that giving us strong encryption on data, and (as far as we know) unbreakable authentication. Stonehouse is the minimum you would use over public networks and assures clients that they are speaking to an authentic server while allowing any client to connect. **It is less secure but at the same time faster than IronHouse security mechanism.**

* **Ironhouse:** which further extends Stonehouse with client public key authentication. This is the strongest security model we have today, protecting against every attack we know about, except _end-point attacks_. **Its enhanced security comes at a price of additional latency.**

&nbsp;

### Key Features:
* Supports the two most powerful **ZMQ security layers:** _StoneHouse & IronHouse_
* Auto-generates, validates & stores the public+secret keypair safely.
* Compatible with any messaging pattern and exclusive [_Multi-Server mode_](https://github.com/abhiTronix/vidgear/wiki/Multi-Server-Mode-for-NetGear-API)
* Strong data encryption & Unbreakable authentication.
* Able to protect against any **man-in-the-middle (MITM)** attacks.
* Minimum hassle and very easy to enable and use.


&nbsp;


---

### Important :warning:

* **In Secure Mode:**
  * _`secure_mode` value at the Client's end **MUST** match exactly the Server's end, i.e. `IronHouse` security layer is only compatible with `IronHouse` and not with `StoneHouse`_

  * _The public+secret keypair/certificates generated at the Server end **MUST** be made available at client's end too for successful authentication and vice-versa, If mismatched, **NO** connection will be established and failure will occur._

  * _By Default, the public+secret keypair/certificates will be generated/stored/read at the home directory of your machine in the `.vidgear` folder (for e.g `/home/foo/.vidgear` on Linux). But you can also use [`'custom_cert_location'`](#parameters) attribute to set a custom location/path of a directory to generate/store these keypairs._

  * _**DO NOT** share generated public+secret keypairs with anyone outside the network to avoid any potential security breach. You can use [`'overwrite_cert'`](#parameters) parameter anytime to regenerate a new keypair every time at the time of initialization at client-end._

  * _`IronHouse` is the strongest Security Layer available, therefore it involves certain security checks that leads to  **ADDITIONAL LATENCY**._

* ***This feature only supports Python 3 and above, and also `libzmq` library version >= 4.0.***

* ***This feature as of now only available with the [`testing`](https://github.com/abhiTronix/vidgear/tree/testing) branch only!***

---

&nbsp;

## Parameters:

**To manipulate this exclusive Secure Mode, NetGear API currently provide following attribute of the [**option](netgear#parameters-and-attributes-wrench) dictionary parameters:**

* **`secure_mode`** (_integer_): This attribute activates and sets the ZMQ security Mechanism. **Its possible values are:** `0`: _Grassland(no security)_ **&** `1`:_StoneHouse_ **&** `2`:_IronHouse_. Its usage is as follows:
    ```python
    options = {'secure_mode':2} #activates IronHouse Security Mechanism
    ```
    **:bulb: See its usage example [below](#usage)**

* **`custom_cert_location`** (_string_): This attribute sets a custom user-defined location/path to directory to generate/store public+secret keypair/certificates. This will thereby creates a `.vidgear` folder(only if not available) at the given custom path and then use that directory for reading/writing new keypairs. It can be used as follows:

  ```python
  options = {'secure_mode':2, 'custom_cert_location':'/home/foo/foo1'} #set custom keypair location to '/home/foo/foo1'
  ```

* **`overwrite_cert`** (_bool_): This attribute sets whether to overwrite existing public+secret keypair/certificates and generate new ones to protect against any potential security breach at client-end only. If set to `True` a new keypair will be generated during initialization and old will be removed. Its usage is as follows:

    ```python
    options = {'secure_mode':2, 'overwrite_cert':True} #a new keypair will be generated
    ```
    ***:warning: `overwrite_cert` param is disabled for client-end***
&nbsp;

# Usage:

_**:bulb:NOTE:** For sake of simplicity in these examples, We will use a bare minimum example, but this Secure mode can be activated/**compatible with any NetGear API messaging pattern and exclusive mode** like [_Multi-Server mode_](https://github.com/abhiTronix/vidgear/wiki/Multi-Server-Mode-for-NetGear-API) similarly._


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


_In this Bare-Minimum example we will implement the `StoneHouse` Security Mechanism on our local system._

### A. Server End:(Bare-Minimum example)

Open your favorite terminal and execute the following python code:

**Note::bulb:** _You can end streaming anytime on both server and client-side by pressing [Ctrl+c] on your keyboard!_ 

```python
# import libraries
from vidgear.gears import VideoGear
from vidgear.gears import NetGear

options = {'secure_mode':1} #activate StoneHouse security mechanism

stream = VideoGear(source='test.mp4').start() #Open any video stream
server = NetGear(pattern = 1, logging = True, **options) #Define netgear server and activate StoneHouse security mechanism with default settings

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

options = {'secure_mode':1} #activate StoneHouse security mechanism

#define netgear client with `receive_mode = True` and and activate StoneHouse security mechanism with default settings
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
