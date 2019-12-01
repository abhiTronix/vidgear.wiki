<h1 align="center">
  <img src="https://abhitronix.github.io/img/vidgear/vidgear logo.svg" alt="VidGear Logo" width="50%"/>
</h1>

# Bi-directional Mode: Bidirectional Data Transfer in NetGear API

**Bi-directional Mode** _provides seamless support for bi-directional data transmission between receiver(client) and sender(server) through bi-directional synchronous messaging patterns such as `zmq.PAIR` (ZMQ Pair Pattern) & `zmq.REQ/zmq.REP` (ZMQ Request/Reply Pattern). Using this mode the User can now send data(of any datatype) from `recv()` function through [`return_data`](https://github.com/abhiTronix/vidgear/wiki/Bidirectional-Mode%3A-Bidirectional-Data-Transfer-in-NetGear-API/_edit#parameters) parameter from client's end, back to `send()` function at server's end easily. **This mode can be easily activated through `'bidirectional_mode'` boolean attribute in [**option](netgear#parameters-and-attributes-wrench) dictionary parameter of the Netgear API during its initialization.**_

&nbsp;

### Key Features:
* enables seamless bi-directional data transmission 
* Support for `zmq.PAIR` & `zmq.REQ/zmq.REP` messaging patterns only.
* Support for sending data of any datatype.
* Minimum hassle and extremely easy to enable and use.

&nbsp;


---

### Important :warning:

* **In Bi-directional Mode:**
  * _`zmq.PAIR` (ZMQ Pair) & `zmq.REQ/zmq.REP` (ZMQ Request/Reply) are only supported messaging patterns. Accessing this mode in any other messaging pattern will result in **ValueError**._
  * _[_Multi-Server mode_](https://github.com/abhiTronix/vidgear/wiki/Multi-Server-Mode-for-NetGear-API) is **NOT** supported with this mode due to incompatibility. **:warning: If both modes enabled at the same time then Bi-directional Mode will be DISABLED automatically.**_

*  **Bi-directional Mode will lead to additional LATENCY depending upon the size of the data being transfer bidirectionally. User discretion is advised.**

* ***This feature as of now only available with the [`testing`](https://github.com/abhiTronix/vidgear/tree/testing) branch only!***

---
&nbsp;

## Attributes & Parameters:

### Attributes:
**To enable this exclusive Bi-directional Mode, NetGear API currently provide following attribute of the [**option](netgear#parameters-and-attributes-wrench) dictionary parameters:**

* **`bidectional_mode`** (_bool_): This attribute enables Bi-directional Mode for bi-directional data transmission. Its usage is as follows:
    ```python
    options = {'bidectional_mode':True} #activates Bi-directional Mode
    ```
    **:bulb: See its usage example [below](#usage)**

### Parameters:
**To send data directly through `recv()` function, NetGear API provides `return_data` as parameter for `recv()` at client's end:**

* **`return_data`** : enables us to send data(_of any datatype_) directly to `send()` through `recv()` function. **See its usage example [below](#usage)**

&nbsp;
