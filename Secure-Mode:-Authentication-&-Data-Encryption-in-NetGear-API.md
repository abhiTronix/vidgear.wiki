<h1 align="center">
  <img src="https://abhitronix.github.io/img/vidgear/vidgear logo.svg" alt="VidGear Logo" width="50%"/>
</h1>

# Secure Mode: Authentication & Data Encryption in NetGear API

**Secure Mode** _provides easy access to powerful, smart & secure ZeroMQ's Security Layers in NetGear API that enables strong encryption on data, and (as far as we know) unbreakable authentication between the Server and the Client with the help of custom certificates/keys and brings cheap, standardized privacy and authentication for distributed systems over the network. It uses a new wire protocol, [**ZMTP 3.0**](http://zmtp.org/), that adds a security handshake to all ZeroMQ connections and a new security protocol, [**CurveZMQ**](http://curvezmq.org/), that implements "perfect forward security" between two ZeroMQ peers over a TCP connection. **This mode can be easily activated through `secure_mode` integer attribute in [**option](netgear#parameters-and-attributes-wrench) dictionary parameter of the Netgear API during its initialization. It's possible values are:** `0`: Grassland(no security), `1`: StoneHouse, `2`: IronHouse_


&nbsp;

### This mode supports the two most powerful ZMQ security layers:

* **Stonehouse:** which switches to the [**_CURVE_**](http://curvezmq.org/) security protocol, that giving us strong encryption on data, and (as far as we know) unbreakable authentication. Stonehouse is the minimum you would use over public networks and assures clients that they are speaking to an authentic server while allowing any client to connect. **It is less secure but at same time faster than IronHouse security mechanism.**

* **Ironhouse:** which further extends Stonehouse with client public key authentication. This is the strongest security model we have today, protecting against every attack we know about, except _end-point attacks_. **Its enhanced security comes at a price of additional latency.**

&nbsp;

### Key Features:
* Supports the two most powerful ZMQ security layers: _StoneHouse & IronHouse_
* Auto-generates, validates & stores the public+secret keypair safely.
* Compatible with any messaging pattern and exclusive [_Multi-Server mode_](https://github.com/abhiTronix/vidgear/wiki/Multi-Server-Mode-for-NetGear-API)
* Strong data encryption & Unbreakable authentication.
* Able to protect against any **man-in-the-middle (MITM)** attacks.
* Minimum hassle and very easy to enable and use.


&nbsp;



