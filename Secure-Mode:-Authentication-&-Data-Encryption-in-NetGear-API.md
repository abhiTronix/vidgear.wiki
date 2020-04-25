<h1 align="center">
  <img src="https://abhitronix.github.io/img/vidgear/vidgear logo.svg" alt="VidGear Logo" width="50%"/>
</h1>

# Secure Mode: Authentication & Data Encryption in NetGear API

> _Secure Mode provides easy access to powerful, smart & secure ZeroMQ's Security Layers in NetGear API that enables strong encryption on data, and unbreakable authentication between the Server and the Client with the help of custom Certificates/keys and brings cheap, standardized privacy and authentication for distributed systems over the network._

Secure Mode uses a new wire protocol, [**ZMTP 3.0**](http://zmtp.org/), that adds a security handshake to all ZeroMQ connections and a new security protocol, [**CurveZMQ**](http://curvezmq.org/), that implements "perfect forward security" between two ZeroMQ peers over a TCP connection. 

Secure Mode can be easily activated in NetGear through `'secure_mode'` _(integer)_ attribute in its [`**option`](netgear#parameters-and-attributes-wrench) dictionary parameter, during its initialization.

&nbsp;

&nbsp;

### Table of Contents:

* [**Supported ZMQ security layers**](#supported-zmq-security-layers)
* [**Key Features**](#key-features)
* [**Important Information**](#important-information-warning)
* [**Attributes**](#attributes)
* [**Basic Usage**](#basic-usage)

&nbsp;

&nbsp;

### Supported ZMQ security layers:

Secure mode as of now, supports the two powerful ZMQ security layers:

* **Stonehouse:** which switches to the [**_CURVE_**](http://curvezmq.org/) security protocol, that giving us strong encryption on data, and (as far as we know) unbreakable authentication. Stonehouse is the minimum you would use over public networks and assures clients that they are speaking to an authentic server while allowing any client to connect. _This security layer is less secure but at the same time faster than IronHouse security mechanism._

* **Ironhouse:** which further extends *Stonehouse* with client public key authentication. This is the strongest security model we have today, protecting against every attack we know about, except _end-point attacks_. _This security layer enhanced security comes at a price of additional latency._

&nbsp;

&nbsp;

### Key Features:

* _Supports the two powerful **ZMQ security layers:** StoneHouse & IronHouse_

* _Auto-generates, validates & stores the public+secret Keypair safely._

* _Compatible with any messaging pattern and exclusive modes._

* _Strong data encryption & Unbreakable authentication._

* _Able to protect against any **man-in-the-middle (MITM)** attacks._

* _Minimum hassle and very easy to enable and use._


&nbsp;

&nbsp;


---

### Important Information :warning:

* **In Secure Mode:**

  * _`secure_mode` value at the Client's end **MUST** match exactly the Server's end (i.e. **IronHouse** security layer is only compatible with **IronHouse** and not with **StoneHouse**)._

  * _The Public+Secret Keypair/Certificates generated at the Server end **MUST** be made available at client's end too for successful authentication and vice-versa. If mismatched, connection failure will occur._

  * _By Default, the Public+Secret Keypair/Certificates will be generated/stored at the Home directory of your machine in the `.vidgear` folder (for e.g `/home/foo/.vidgear` on Linux). But you can also use [`'custom_cert_location'`](#attributes) attribute to set a custom location/path of a directory to generate/store these Keypairs._

  * _**DO NOT** share generated public+secret Keypairs with anyone outside the network to avoid any potential security breach. You can use [`'overwrite_cert'`](#attributes) parameter anytime to regenerate a new Keypair, during NetGear initialization, anytime at Server end. But make sure newly generated Keypair at the Server end **MUST** be made available at client's end too._

  * _**IronHouse** is the strongest Security Layer available, but it involves certain security checks that lead to  **ADDITIONAL LATENCY**._

* *This feature only supports `libzmq` library version >= 4.0.*

---

&nbsp;

&nbsp;

## Attributes:

To manipulate this exclusive Secure Mode, NetGear API currently provide following attribute for its [`**option`](netgear#parameters-and-attributes-wrench) dictionary parameter:

* `secure_mode` (_integer_) : This attribute activates and sets the ZMQ security Mechanism. Its possible values are: `1`(_StoneHouse_) & `2`(_IronHouse_), and its default value is `0`(_Grassland(no security)_). Its usage is as follows:
  
  ```python
  options = {'secure_mode':2} #activates IronHouse Security Mechanism
  ```

* **`custom_cert_location`** (_string_): This attribute sets a custom location/path to directory to generate/store Public+Secret Keypair/Certificates for enabling encryption. This attribute will force NetGear to create `.vidgear` folder _(only if not available)_ at the assigned custom path _(instead of home directory)_, and then use that directory for storing new Keypairs/Certificates. It can be used as follows:

  ```python
  options = {'secure_mode':2, 'custom_cert_location':'/home/foo/foo1/foo2'} # set custom Keypair location to '/home/foo/foo1/foo2'
  ```

* **`overwrite_cert`** (_bool_): **[For Server-end only]** This attribute sets whether to overwrite existing Public+Secret Keypair/Certificates and re-generate new ones, to protect against any potential security breach. If set to `True` a new Keypair/Certificates will be generated during NetGear initialization in place of old ones. Its usage is as follows:

  ```python
  options = {'secure_mode':2, 'overwrite_cert':True} #a new Keypair will be generated
  ```

  :warning: *`overwrite_cert` param is disabled for client-end*


&nbsp;

&nbsp;

# Basic Usage:

:bulb: _For sake of simplicity in these examples, We will use a bare minimum example, but this Secure mode is compatible with any NetGear API messaging pattern and exclusive modes._

&nbsp;

In this Bare-Minimum example we will implement the **StoneHouse** Security Mechanism.

### Server End:(Bare-Minimum Example)

Open your favorite terminal and execute the following python code:

**Tip :bulb: :** _You can end streaming anytime by pressing **`[Ctrl+C]`/`[⌘+C]`** on your keyboard!_ 

```python
# import required libraries
from vidgear.gears import VideoGear
from vidgear.gears import NetGear

# open any valid video stream(for e.g `test.mp4` file)
stream = VideoGear(source='test.mp4').start()

#activate StoneHouse security mechanism
options = {'secure_mode':1} 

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

# activate StoneHouse security mechanism
options = {'secure_mode':1}

#define Netgear Client with `receive_mode = True` and defined parameter
client = NetGear(pattern = 1, receive_mode = True, logging = True, **options)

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
