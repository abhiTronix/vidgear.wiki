<h1 align="center">
  <img src="https://abhitronix.github.io/img/vidgear/vidgear logo.svg" alt="VidGear Logo" width="50%"/>
</h1>

# NetGear_Async API 

> **NetGear_Async is [NetGear](https://github.com/abhiTronix/vidgear/wiki/NetGear) API on steroids. :fire:**

NetGear_Async is invented for *uninterrupted network performance with excellent system-resources handling, insignificant latency, and no fancy stuff.*

NetGear_Async is *asynchronous I/O API built on [**AsyncIO ZmQ API**](https://pyzmq.readthedocs.io/en/latest/api/zmq.asyncio.html) and powered by state-of-the-art asyncio event loop called [**`uvloop`**](https://github.com/MagicStack/uvloop), to achieve unmatchable high-speed and lag-free video streaming over the network with minimal resource constraint.*

NetGear_Async provides _complete server-client handling and options to use variable protocols/patterns but **NO**  support for any [**NetGear Exclusive modes**](https://github.com/abhiTronix/vidgear/wiki/NetGear#modes-of-operation)._ It supports all four ZeroMQ messaging patterns: i.e `zmq.PAIR`, `zmq.REQ/zmq.REP`, `zmq.PUB/zmq.SUB`, and `zmq.PUSH/zmq.PULL` , whereas supported protocol are: `'tcp'` and `'ipc'`. 

&nbsp; 

---

### Important :warning:

* **NetGear_Async API is available for Python 3.6 and above versions only.**  
* **NetGear_Async API as of now only available with the [Testing Branch](https://github.com/abhiTronix/vidgear#option-3-clone-the-repository) only.**
----

&nbsp; 

&nbsp;

## Importing

You can import NetGear_Async as follows:
```python
from vidgear.gears.async import NetGear_Async
```

&nbsp; 

&nbsp;