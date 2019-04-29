# WriterGear Class :gear: 

`WriteGear` contains advanced tools that enable High-Speed Lossless Video Encoding with Compression capabilities within Vidgear. This class basically pipelines, processes, encodes and finally writes video frames into a valid Video File. It operates in the following two modes:

1. **In Compression Mode:** WriteGear utilizes [**FFmpeg**](https://ffmpeg.org/)(_a powerful tool that can do almost anything you can imagine with multimedia files_) powerful encoders to encode and reduce the output to a smaller size, without sacrificing the video quality. This class gives us silent and flexible control to use all the parameters available within FFmpeg to manipulate the properties (`quality, codecs, format, and size, etc.`) of output video and it robustly handles errors/warnings on the way. **Check out this Mode's more detailed Usage [here]().**

2. **In Non-Compression Mode:** WriteGear also supports basic OpenCV's inbuilt [**VideoWriter class**](https://docs.opencv.org/3.4/d8/dfe/classcv_1_1VideoCapture.html). It also similarly supports parameters/properties manipulation of OpenCV VideoWriter, but this mode lacks the ability to compress video while encoding. **Check out this Mode's more detailed Usage [here]().**

---

### Warning: :warning: 
**`In case, This class fails to detect valid FFmpeg executables on your system(_even if Compression mode is enabled_), It can automatically fallbacks to Non-Compression Mode.`**

---

