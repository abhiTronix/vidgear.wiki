<h1 align="center">
  <img src="https://abhitronix.github.io/img/vidgear/vidgear logo.svg" alt="VidGear Logo" width="50%"/>
</h1>

# Threaded Queue Mode 

Threaded Queue Mode is designed exclusively for VidGear for its Videocapture and Network APIs(_i.e CamGear, ScreenGear, VideoGear, and NetGear(Client's end)_) for achieving high-performance, synchronized and error-free frame handling with Multi-Threading. 

This Mode is enabled by default for any input video stream - including Network Streams except any real-time Camera Feed/devices.

&nbsp;

&nbsp;

### Table of Contents

* [What's the importance of Threaded Queue Mode?](#whats-the-importance-of-threaded-queue-mode)
* [Features](#features)
* [Important Information](#warning-important-information)
* [Manually Disabling/Enabling of Threaded Queue Mode](#manually-disablingenabling-of-threaded-queue-mode)

&nbsp; 

&nbsp; 

### What's the importance of Threaded Queue Mode?

VidGear's videocapture APIs in layman's words employs python [**Multi-threading ➶**](https://docs.python.org/3/library/threading.html) to separate various tasks(such as encoding, decoding) to multiple independent threads. These threads executes different video processing operations at the same time in the background([daemon ➶](https://en.wikipedia.org/wiki/Daemon_(computing))) by overlapping the waiting times. In this way, VidGear APIs keeps on processing frames faster in background regardless of how sluggish is the main python thread in our python application is. But, this approach may have a downside too and may result in undesired effects like frame-skipping, race-condition, etc., _Therefore to prevent these problems, we introduced exclusive **Thread-Queue-Mode** for VidGear, which utilizes thread-safe, memory efficient fixed-size [**deques ➶**](https://docs.python.org/3.8/library/collections.html#collections.deque) with approximately the same O(1) performance in either direction. This monitored `deque` always maintains a fixed-length frame buffer in the memory and blocks the thread if the queue is full, or otherwise pops out the frames synchronously and efficiently without any obstructions._

&nbsp;

&nbsp; 

### Features:

* _Enables Blocking, Sequential and Threaded LIFO Frame Handling._

* _It Sequentially adds and releases frames to/from `deque` and handles the overflow of this queue._

* _It utilizes `deques` that support thread-safe, memory efficient appends and pops from either side with approximately the same O(1) performance in either direction._

* _Requires less RAM at due to buffered frames in the `deque`._

&nbsp;

&nbsp; 

---
### :warning: Important Information: 

*  *[**Direct Colorspace conversion**](https://github.com/abhiTronix/vidgear/wiki/Colorspace-Manipulation#there-are-two-ways-to-alter-colorspace) may result in delayed results, only when this mode is activated*

*  *This mode **CANNOT** be applied to Live Hardware Camera Feed/Devices.*
---

&nbsp;

&nbsp;

## Manually Disabling/Enabling of Threaded Queue Mode:

> _To manually alter Threaded Queue Mode mode, VidGear provides **`THREADED_QUEUE_MODE`** attribute for its videocapture APIs._ 

&nbsp;

---
### ⚠️ Warnings:

* *This **`THREADED_QUEUE_MODE`** attribute DOES **NOT** work with Live Hardware Camera Feed/Devices*

* *This **`THREADED_QUEUE_MODE`** attribute is **NOT** supported by ScreenGear & NetGear API as Threaded Queue Mode is essential for their core operations.*

* ***Disabling Threaded Queue Mode may result in undesired behaviors and bugs such as Non-Blocking frame handling, frame-skipping, etc.** More Insight can be found [here ➶](https://github.com/abhiTronix/vidgear/issues/20#issue-452339596)*.
---

**`THREADED_QUEUE_MODE`** attribute can be used to override this mode to `False`(_disable_) or `True`(_enable_), by passing it to `**options` dictionary parameter of the given API as follows:

```python
options = {'THREADED_QUEUE_MODE': False} #to disable Threaded Queue Mode. 
```

&nbsp; 
