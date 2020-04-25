<h1 align="center">
  <img src="https://abhitronix.github.io/img/vidgear/vidgear logo.svg" alt="VidGear Logo" width="50%"/>
</h1>

# Frame Encoding/Decoding Compression capabilities for NetGear API

> *NetGear API now supports real-time frame Encoding/Decoding compression capabilities for optimizing performance while sending frames over the network, by encoding the frame before sending it, and decoding it on the client's end automatically all in real-time.*

This feature aid us to achieve better control over the compression of the frame being sent over the network and thereby helps in optimizing the performance at the cost of quality. 

To enable this feature, NetGear API utilizes **OpenCV's [imencode](https://docs.opencv.org/3.4/d4/da8/group__imgcodecs.html#ga26a67788faa58ade337f8d28ba0eb19e) & [imdecode](https://docs.opencv.org/3.4/d4/da8/group__imgcodecs.html#ga26a67788faa58ade337f8d28ba0eb19e) methods** in conjunction with its flexible APIs at the Server end and Client end respectively. 

This feature can be easily activated in NetGear API through [`compression_format`](#attributes) _(string)_ and [`compression_format`](#attributes) _(int & list/tuple)_ attributes of its `**option` dictionary parameter at the Server and Client end, during its initialization.


&nbsp;

&nbsp;


### Table of Contents:

* [**Key Features**](#key-features)
* [**Important Information**](#important-information-warning)
* [**Attributes**](#attributes)
* [**Basic Usage**](#basic-usage)

&nbsp;

&nbsp;

### Key Features:

- _enables compression support through resal-time frame encoding on the server-side_

- _client-side decodes frame automatically based on the encoding used_

- _Encoding and decoding supports all Format-specific flags_

- _support for `JPG`, `PNG` & `BMP` encoding formats_

- _provides exclusive options attribute `compression_format` & `compression_param` to tweak this feature_

- _Compatible with any messaging pattern and exclusive Multi-Server mode_


&nbsp;

&nbsp;

---
### Important Information :warning:

- *This feature only supports `JPG/JPEG`, `PNG` & `BMP` encoding formats as of now.*

- *Incorrect Format-specific parameters through `compression_param` attribute are skipped automatically.*
---

&nbsp;

&nbsp;

## Attributes:

To manipulate this feature, NetGear API currently provide following attribute for its [`**option`](netgear#parameters-and-attributes-wrench) dictionary parameter:

* `compression_format` (_string_): **[For Server's End only]** This attribute activates compression with selected encoding format at the server's end. Its possible valid values are: `'.jpg'`/`'.jpeg'` or `'.png'` or `'.bmp'`, and its usage is as follows:
    
  ```python
  options = {'compression_format': '.jpg'} #activates jpeg encoding
  ```

  💡 _See usage example [below 🔽](#basic-usage)._

* `compression_param` (_int & list/tuple_): This attribute allow us to pass different format-specific [**encoding parameters** _(such as  compression quality)_](https://docs.opencv.org/3.4/d4/da8/group__imgcodecs.html#ga461f9ac09887e47797a54567df3b8b63) and [**decoding flags**](https://docs.opencv.org/3.4/d4/da8/group__imgcodecs.html#ga26a67788faa58ade337f8d28ba0eb19e). Its possible value are as follows:

  :warning: _Wrong/Invalid Format-specific parameters or flag will be skipped/discarded automatically!_

  * **Encoding Usage(For Server's end only):** Its value can be a _list/tuple_ of parameter values for Encoding as follows:

    ```python
    options = {'compression_format': '.jpg', 'compression_param':[cv2.IMWRITE_JPEG_QUALITY, 80]} # activate jpeg encoding optimizations and compression quality 80
    ```

    :bulb: _All supported encoding(`Imwrite`) Flags can be found [here ➶](https://docs.opencv.org/3.4/d4/da8/group__imgcodecs.html#ga292d81be8d76901bff7988d18d2b42ac)_

  * **Decoding Usage(For Client's end only):** Its value can be a decoding flag(_integer_) as follows:
    ```python
    options = {'compression_param':cv2.IMREAD_UNCHANGED} # decode image as is with alpha channel
    ```
    :bulb: _All supported decoding(`Imread`)Flags can be found [here ➶](https://docs.opencv.org/3.4/d4/da8/group__imgcodecs.html#ga61d9b0126a3e57d9277ac48327799c80)_

&nbsp;

&nbsp;

# Basic Usage:

:bulb: _For sake of simplicity in these examples, We will use a bare minimum example, but this feature is **compatible with any NetGear API messaging pattern and exclusive mode** similarly._


&nbsp;


In this Bare-Minimum example, we will send frames over the network from Server's end to Client's end with **JPEG** encoding and set its compression quality to half _(i.e. 50)_, and then decode received frames Client's end automatically:

### A. Server End:(Bare-Minimum Example)

Open your favorite terminal and execute the following python code:

**Tip :bulb: :** _You can end streaming anytime by pressing **`[Ctrl+C]`/`[⌘+C]`** on your keyboard!_ 

```python
# import required libraries
from vidgear.gears import VideoGear
from vidgear.gears import NetGear

# open any valid video stream(for e.g `test.mp4` file)
stream = VideoGear(source='test.mp4').start()

# activate jpeg encoding and specify other related parameters
options = {'compression_format': '.jpg', 'compression_param':[cv2.IMWRITE_JPEG_QUALITY, 50]} 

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

# define decode image as 3 channel BGR color image
options = {'compression_param':cv2.IMREAD_COLOR}

#define Netgear Client with `receive_mode = True` and defined parameter
client = NetGear(receive_mode = True, pattern = 1, logging = True, **options)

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
