<h1 align="center">
  <img src="https://abhitronix.github.io/img/vidgear/vidgear logo.svg" alt="VidGear Logo" width="50%"/>
</h1>

# Multi-Server Mode for NetGear API 

_This mode is exclusive designed NetGear API for robustly handles Multiple Servers at once through exclusive Publish/Subscribe (`zmq.PUB/zmq.SUB`) messaging pattern thereby providing access to seamless Live Streams across the various device in a network at the same time._ 
* Each new Server on the network can be identified on the single Client's end by using its **unique port address**. Also, it exhibits a feature where if all the connected servers on the network get disconnected, the client itself automatically exits to save resources. 
* This mode can be activated through `multiserver_mode` boolean attribute of the [**option](netgear#parameters-and-attributes-wrench) dictionary parameter of Netgear API during initialization.

### Important :warning:

**In Multi-Server Mode:**
  * A unique [`port`](netgear#parameters-and-attributes-wrench) address MUST required at each Server, **NO port address must match on Servers end.**
  * A _list/tuple_ of [`port`](netgear#parameters-and-attributes-wrench) addresses of each connected server at clients end.
  * The network IP [`address`](netgear#parameters-and-attributes-wrench) value of each Server MUST exactly match the Client. 
  * If all the connected servers on the network get disconnected, the client itself automatically exits to save resources.


