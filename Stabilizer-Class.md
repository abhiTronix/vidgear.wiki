<h1 align="center">
  <img src="https://abhitronix.github.io/img/vidgear/vidgear logo.svg" alt="VidGear Logo" width="50%"/>
</h1>

# Stabilizer Class API

This is an auxiliary class that enables Real-time Video Stabilization for `vidgear` with minimalistic latency and at the expense of little to no additional computational power requirement. The basic idea behind it is to tracks and save the salient feature array for the given number of frames and then uses these anchor point to cancel out all perturbations relative to it for the incoming frames in the queue. This class relies heavily on [**Threaded Queue mode**](https://github.com/abhiTronix/vidgear/wiki/Threaded-Queue-Mode) for error-free, ultrafast frame handling and it is enabled by default.

### Features :
- Real-time stabilization with low latency and no extra resources.
- Works exceptionally well with low-frequency jitter.
- Compatible with any vidgear's video streams including live network streams.
- Works both standalone and with VidGear Multi-Threaded Classes.


---
#### Warning: :warning:  

* ***The stabilizer may not perform well against High-frequency jitter in video. Use at your own risk!***
---

&nbsp; 

## Importing:

You can import this class as follows:
```python
from vidgear.stabilizer import Stabilizer
```

&nbsp; 

## Usage: :hammer: 

### 1. Using VideoGear Class with stabilization activated
[**See here for details and complete example**](https://github.com/abhiTronix/vidgear/wiki/VideoGear#2-using-real-time-video-stabilizer-)
### 2. Using Stabilizer Class Directly with OpenCV
[**See here for details and complete example**](https://github.com/abhiTronix/vidgear/wiki/Real-time-Video-Stabilization#2-using-stabilizer-class-directly-with-opencv)
### 3. Real-Time Stabilization with other VidGear Multi-Threaded Gears
[**See here for details and complete example**](https://github.com/abhiTronix/vidgear/wiki/Real-time-Video-Stabilization#3-real-time-stabilization-with-other-vidgear-multi-threaded-gears)


&nbsp; 

## Attributes and Parameters: :wrench: 

- **smoothing_radius:**(_int_) to alter averaging window size. It handles the quality of stabilization at the expense of latency and sudden panning. Larger its value, less will be panning, more will be latency and vice-versa. Its default value is `25`.

- **border_size:** (_int_)  to change extended border size that compensates for stabilized output video frames motions. Its default value is `0`(no borders).

- **crop_n_zoom:** (_bool_) it enable the feature where it crops and zooms frames(to original size) to reduce the black borders from stabilization being too noticeable  _(similar to the feature available in Adobe AfterEffects)_. It works in conjunction with the `border_size` parameter, i.e. when this parameter is enabled  `border_size` will be used for cropping border instead of making them. Its default value is `False.`

- **border_type:**(_string_) to change the extended border style. Valid border types are `'black'`, `'reflect'`, `'reflect_101'`, `'replicate'` and `'wrap'`. Its default value is `'black'`

  ***:warning: Altering `border_type` parameter is disabled while `crop_n_zoom` is enabled!***

- **logging:**(_boolean_) set this flag to enable/disable error logging essential for debugging. Its default value is `False`.