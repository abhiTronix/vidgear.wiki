<h1 align="center">
  <img src="https://abhitronix.github.io/img/vidgear/vidgear logo.svg" alt="VidGear Logo" width="50%"/>
</h1>

# Secure Mode: Authentication & Data Encryption in NetGear API

**Secure Mode** _provides easy access to powerful, smart & secure ZeroMQ's Security Layers in NetGear API that enables strong encryption on data, and (as far as we know) unbreakable authentication between the Server and the Client with the help of custom certificates/keys and brings cheap, standardized privacy and authentication for distributed systems over the network. It uses a new wire protocol, [**ZMTP 3.0**](http://zmtp.org/), that adds a security handshake to all ZeroMQ connections and a new security protocol, [**CurveZMQ**](http://curvezmq.org/), that implements "perfect forward security" between two ZeroMQ peers over a TCP connection. **This mode can be easily activated through `secure_mode` integer attribute in [**option](netgear#parameters-and-attributes-wrench) dictionary parameter of the Netgear API during its initialization. Its possible values are:** `0`: Grassland(no security), `1`: StoneHouse, `2`: IronHouse_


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
  * Its value at the Clent's end **MUST** match exactly the Server's end, i.e. `IronHouse` security layer is only compatible with `IronHouse` and not with `StoneHouse`

  * The public+secret keypair/certificates generated at the Server end **MUST** be made available at client's end too for successful authentication and vice-versa, If mismatched, no connection will be established and failure will occur.

  * By Default, the public+secret keypair/certificates will be generated/stored/read at the home directory of your machine in the `.vidgear` folder (for e.g `/home/foo/.vidgear` on Linux). But you can use `custom_cert_location` parameter to set a custom user-defined location/path to the directory to generate/store these keypairs.

  * **DO NOT** share generated public+secret keypairs with anyone outside the network to avoid any potential security breach. You can use `overwrite_cert` parameter anytime to regenerate a new keypair every time at the time of initialization.

  * `IronHouse` is the strongest Security Layer available, therefore it involves certain security checks that add to more _LATENCY_.

* **This feature only supports Python 3 and above, and also `libzmq` library version >= 4.0.**

* **This feature as of now only available with the [`testing`](https://github.com/abhiTronix/vidgear/tree/testing) branch only!**

---

&nbsp;

## Parameters:

**To manipulate this exclusive Secure Mode, NetGear API currently provide following attribute of the [**option](netgear#parameters-and-attributes-wrench) dictionary parameters:**

* `secure_mode` (_integer_): This attribute activates and sets the Secure Mode(a.k.a ZMQ security Mechanism). **Its possible values are:** `0`: _Grassland(no security)_ **&** `1`:_StoneHouse_ **&** `2`:_IronHouse_. Its usage is as follows:
    ```python
    options = {secure_mode:2} #activates IronHouse Security Mechanism
    ```
    **:bulb: See its usage example [below]()**

* `custom_cert_location` (_string_): This attribute sets a custom user-defined location/path to directory to generate/store public+secret keypair/certificates. This will thereby creates a `.vidgear` folder(only if not available) at the given custom path and then use that directory for reading/writing new keypairs. It can be used as follows:

  ```python
  options = {secure_mode:2, custom_cert_location:'/home/foo/foo1'} #set custom keypair location to '/home/foo/foo1'
  ```
  **:bulb: See its usage example [below](#2-implementation-using-various-vidgear-apis-with-netgear-api)**

* `overwrite_cert` (_bool_): This attribute sets whether to overwrite existing public+secret keypair/certificates for enhanced security. If `True` a new keypair will be generated during initialization. Its usage is as follows:

    ```python
    options = {secure_mode:2, overwrite_cert:True} #a new keypair will be generated
    ```
    **:bulb: See its usage example [below](#1-implementation-using-opencv-with-netgear-api)**

&nbsp;


