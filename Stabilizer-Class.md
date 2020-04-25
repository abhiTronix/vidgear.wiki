<h1 align="center">
  <img src="https://abhitronix.github.io/img/vidgear/vidgear logo.svg" alt="VidGear Logo" width="50%"/>
</h1>

# Stabilizer Class API

> This is an auxiliary class that enables Real-time Video Stabilization for `vidgear` with minimalistic latency and at the expense of little to no additional computational requirement. 

The basic idea behind it is to tracks and save the salient feature array for the given number of frames and then uses these anchor point to cancel out all perturbations relative to it for the incoming frames in the queue. This class relies heavily on [**Threaded Queue mode**](https://github.com/abhiTronix/vidgear/wiki/Threaded-Queue-Mode) for error-free, ultra-fast frame handling.

&nbsp; 

&nbsp; 

### Table of Contents:

* [**Features**](#features)
* [**Important Information**](#important-information-warning)
* [**Importing**](#importing)
* [**Usage**](#usage-hammer)
  * [Using VideoGear Class with stabilization activated](#1-using-videogear-class-with-stabilization-activated)
  * [Using Stabilizer Class Directly with OpenCV](#2-using-stabilizer-class-directly-with-opencv)
  * [Using Stabilizer Class with other Gears](https://github.com/abhiTronix/vidgear/wiki/Real-time-Video-Stabilization/_edit#3-using-stabilizer-class-with-other-gears)
* [**Parameters and Attributes**](#parameters-and-attributes-wrench)

&nbsp; 

&nbsp; 


### Features :

- _Real-time stabilization with low latency and no extra resources._

- _Works exceptionally well with low-frequency jitter._

- _Compatible with any vidgear's videocapture streams._

- _Works both standalone and with VidGear Multi-Threaded Classes._

&nbsp; 

&nbsp; 

---
### Important Information: :warning:  

* *The stabilizer may not perform well against High-frequency jitter in video. Use at your own risk!*

* *It is advised to enable logging (`logging = True`) on the first run, to easily identify any runtime errors.*

---

&nbsp; 

&nbsp; 

## Importing:

You can import this class as follows:
```python
from vidgear.stabilizer import Stabilizer
```

&nbsp;

&nbsp;  

## Usage: :hammer: 

### 1. Using VideoGear Class with stabilization activated
[**See here for details and complete example ➶**](https://github.com/abhiTronix/vidgear/wiki/VideoGear#2-using-real-time-video-stabilizer-)
### 2. Using Stabilizer Class Directly with OpenCV
[**See here for details and complete example ➶**](https://github.com/abhiTronix/vidgear/wiki/Real-time-Video-Stabilization#2-using-stabilizer-class-directly-with-opencv)
### 3. Using Stabilizer Class with other Gears
[**See here for details and complete example ➶**](https://github.com/abhiTronix/vidgear/wiki/Real-time-Video-Stabilization#3-real-time-stabilization-with-other-gears)


&nbsp; 

&nbsp; 

## Attributes and Parameters: :wrench: 

- **`smoothing_radius`** (_integer_) : to alter averaging window size. It basically handles the quality of stabilization at the expense of latency and sudden panning. Larger its value, less will be panning, more will be latency and vice-versa. Its default value is `25`.

- **`border_size`** (_integer_) : enables the feature to extend border size that compensates for stabilized output video frames motions. Its default value is `0`(no borders). 

- **`crop_n_zoom`** (_boolean_) : enables the feature where it crops and zooms frames(to original size) to reduce the black borders from stabilization being too noticeable _(similar to the Stabilized, cropped and Auto-Scaled feature available in Adobe AfterEffects)_. It simply works in conjunction with the `BORDER_SIZE` attribute, i.e. when this attribute is enabled,  `BORDER_SIZE` will be used for cropping border instead of extending them. Its default value is `False.`

- **`border_type`** (_string_) : to change the extended border style. Valid border types are `'black'`, `'reflect'`, `'reflect_101'`, `'replicate'` and `'wrap'`, learn more about it [here](https://docs.opencv.org/3.1.0/d2/de8/group__core__array.html#ga209f2f4869e304c82d07739337eae7c5). Its default value is `'black'`.

  ***:warning: Altering `border_type` parameter is disabled while `crop_n_zoom` is enabled!***

- **`logging`** (_boolean_) : set this flag to enable/disable error logging essential for debugging. Its default value is `False`.

&nbsp; 
