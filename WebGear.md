<h1 align="center">
  <img src="https://abhitronix.github.io/img/vidgear/vidgear logo.svg" alt="VidGear Logo" width="50%"/>
</h1>

# WebGear API

**WebGear is a powerful [ASGI](https://asgi.readthedocs.io/en/latest/) Video-streamer API**, _that is built upon [Starlette](https://www.starlette.io/) - a lightweight ASGI framework/toolkit, which is ideal for building high-performance asyncio services._ 

WebGear API provides **a highly extensible asyncio wrapper around Starlette ASGI application and easy access to its various components independently.** Thereby implementing the ability to flexibly interact with the Starlette's ecosystem of shared middleware and mountable applications & seamless access to its various [Response classes](https://www.starlette.io/responses/), [Routing tables](https://www.starlette.io/routing/), [Static Files](https://www.starlette.io/staticfiles/), [Templating engine(with Jinja2)](https://www.starlette.io/templates/), etc. 

In simple words, WebGear can **acts as robust Live Video Streaming Server that transfers live video frames to any web browser on a network in real-time.** It addition to this, WebGear **provides a special internal wrapper around [VideoGear API](https://github.com/abhiTronix/vidgear/wiki/VideoGear#videogear-api)**, which itself provides internal access to both [CamGear](CamGear) and [PiGear](PiGear) APIs thereby granting it exclusive power for streaming frames incoming from any device/source. On the plus side, this wrapper provides WebGear exclusive features like ***streaming [stabilization enabled live video frames](https://github.com/abhiTronix/vidgear/wiki/Advanced-WebGear-API-Usage#d2-using-webgear-api-with-real-time-video-stabilization-enabled) in real-time.***

&nbsp; 

---

### Important :warning:

* *WebGear API is available for Python 3.6 and above versions only.*

* *WebGear API as of now only available with the [Testing Branch](#requirements) only.*

* *It is advised to enable logging (`logging = True`) on the first run, to easily identify any runtime errors.*
----

&nbsp; 

&nbsp;

### Table of Contents:

* [**Data-Files Auto-Generation WorkFlow**](#data-files-auto-generation-workflow)
  * [Default Location](#default-location)
  * [Auto-Generation process](#auto-generation-process)
* [**Importing**](#importing)
* [**Outputs**](#outputs)
  * [Index.html](#indexhtml)
  * [404.html](#404html)
  * [500.html](#500html)
* [**Usage**](#usage)
  * [Requirements](#requirements)
  * [Basic Usage](#basic-usage-bare-minimum)
    * [Programmatically](#a-programmatically)
    * [From Terminal command line](#b-from-terminal-command-line)
* [**Advanced Usage**](#advanced-usage)
* [**Parameters and Attributes**](#parameters-and-attributes-wrench)
  * [WebGear specific parameters](#webgear-specific-parameters)

&nbsp; 

&nbsp; 

## Data-Files Auto-Generation WorkFlow:

On initializing WebGear API, it automatically checks for three critical data-files i.e `index.html`, `404.html` & `500.html` in `templates` folder at the [*default location*](#default-location):
* **If data-files found:** it will proceed normally for instantiating the Starlette application.
* **If data-files not found:** it will trigger the [**Auto-Generation process**](#auto-generation-process)

### Default Location:
* A _default location_ is the path of the directory where data files/folders are downloaded/generated/saved.
* By default, the `.vidgear` the folder at the home directory of your machine _(for e.g `/home/foo/.vidgear` on Linux)_ serves as the _default location_.
* But, _You can also use WebGear's [`custom_data_location`](https://github.com/abhiTronix/vidgear/wiki/WebGear#attributes-and-parameters-wrench) dictionary attribute to change/alter *default location* path to somewhere else._
* **Tip:bulb:** You can set [`logging=True`](https://github.com/abhiTronix/vidgear/wiki/WebGear#attributes-and-parameters-wrench) during initialization, for easily identifying the selected _default location_, which will be something like this _(on a Linux machine)_:
  ```sh
  WebGear :: DEBUG :: `/home/foo/.vidgear` is the default location for saving WebGear data-files.
  ```

### Auto-Generation process:
* On triggering this process, WebGear API creates `templates` and `static` folders along with `js`, `css`, `img` sub-folders at the assigned [*default location*](#default-location).
* Thereby at this [*default location*](#default-location), **the necessary default data files will be downloaded from [Github Server](https://github.com/abhiTronix/webgear_data) in respective folders in the following order:**

```shellsession
	.vidgear
	├── static
	│   ├── css
	│   │   ├── bootstrap.min.css
	│   │   └── cover.css
	│   ├── img
	│   │   └── favicon-32x32.png
	│   └── js
	│       ├── bootstrap.min.js
	│       ├── jquery-3.4.1.slim.min.js
	│       └── popper.min.js
	└── templates
	    ├── 404.html
	    ├── 500.html
	    ├── base.html
	    └── index.html

	5 directories, 10 files
```
* Finally these downloaded files thereby are verified for errors and API proceeds for instantiating the Starlette application normally.

* **Tip:bulb:** _You can also force trigger the Auto-generation process to overwrite existing data-files using [`overwrite_default_files`](https://github.com/abhiTronix/vidgear/wiki/WebGear#attributes-and-parameters-wrench) dictionary attribute. **Remember only downloaded default data files(given above) will be overwritten in this process, and any other file/folder will NOT be affected.**_


&nbsp; 

&nbsp;

## Importing

You can import WebGear as follows:
```python
from vidgear.gears.asyncio import WebGear
```

&nbsp; 

&nbsp;

## Outputs

_The WebGear API by default uses simple & elegant **Bootstrap's [Cover template](https://github.com/twbs/bootstrap/blob/master/site/content/docs/4.3/examples/cover/index.html), by [@mdo](https://twitter.com/mdo):**_

### Index.html: 
*Can be accessed by visiting WebGear APP server running at [`http://0.0.0.0:8000/`](http://0.0.0.0:8000/):*
<h1 align="center">
  <img src="https://github.com/abhiTronix/Imbakup/raw/master/Images/web.jpg" alt="VidGear Logo" width="60%"/>
</h1>


### 404.html: 
*Appears when respective URL is not found, for example [`http://0.0.0.0:8000/ok`](http://0.0.0.0:8000/ok):*
<h1 align="center">
  <img src="https://github.com/abhiTronix/Imbakup/raw/master/Images/web2.jpg" alt="VidGear Logo" width="60%"/>
</h1>


### 500.html: 
*Appears when an API Error is encountered:*

**:warning: Warning:** _If [`logging`](https://github.com/abhiTronix/vidgear/wiki/WebGear#attributes-and-parameters-wrench) is enabled and an error occurs, then instead of displaying this 500 handler, WebGear will respond with a traceback response._

<h1 align="center">
  <img src="https://github.com/abhiTronix/Imbakup/raw/master/Images/web3.jpg" alt="VidGear Logo" width="60%"/>
</h1>


&nbsp; 

&nbsp;


# Usage:

## Requirements

* **Python 3.6+ already installed.**

* **Clone and install the testing branch as follows:**
  ```sh
  git clone https://github.com/abhiTronix/vidgear.git
  cd vidgear
  git checkout testing
  sudo pip3 install .[asyncio] #install all necessary asyncio requirements
  cd
  ```

* **ASGI Server:** You'll also need to install an ASGI Server to run following WebGear usage examples, and by default WebGear ships the state-of-the-art [**`uvicorn`**](http://www.uvicorn.org/) Server. ***But you can also use other ASGI server such as [`daphne`](https://github.com/django/daphne/), or [`hypercorn`](https://pgjones.gitlab.io/hypercorn/) with it.***

&nbsp;
 
## Basic Usage: (Bare-Minimum)


**_:warning: If you experience any performance-throttling/lag while running this bare-minimum example, then Kindly see [Performance Tweaks ➶](https://github.com/abhiTronix/vidgear/wiki/Advanced-WebGear-API-Usage#a-performance-tweaks-racing_car)_** 

### A. Programmatically:
You can access and run WebGear VideoStreamer Server programmatically in your python script in just a few lines of code  as follows:
```python
#import libs
import uvicorn
from vidgear.gears.asyncio import WebGear

#initialize WebGear app  
web = WebGear(source = "test.mp4")

#run this app on Uvicorn server
uvicorn.run(web(), host='0.0.0.0', port=8000)

#close app safely
web.shutdown()
```
That's all. Now, just run that, and a live video stream can be accessed on any browser at [`http://0.0.0.0:8000/`](http://0.0.0.0:8000/) address.


&nbsp;

### B. From Terminal command line:

_You can access and run WebGear Server directly from the terminal command line, but **make sure your `PYTHON_PATH` is set to python 3.6+ versions only.**_

* **Basic Command:** The following command will run a WebGear VideoStreamer server at [`http://0.0.0.0:8000/`](http://0.0.0.0:8000/):
  ```sh
  python3 -m vidgear.gears.asyncio --source test.avi 

  ```
  which can be accessed on any browser on the network.

* **Advanced:** You can run `help` command to see all the advanced settings with `python3 -m vidgear.gears -h` command you'll see the following output:

  ***:warning: Warning: If you're using `--options/-op` flag then kindly wrap your dictionary value in single `''` or double `""` quotes as shown in [this example](https://github.com/abhiTronix/vidgear/wiki/Advanced-WebGear-API-Usage#terminal-command).***

```shellsession
usage: python -m vidgear.gears.asyncio [-h] [-s SOURCE] [-ep ENABLEPICAMERA] [-S STABILIZE]
				[-cn CAMERA_NUM] [-yt Y_TUBE] [-b BACKEND] [-cs COLORSPACE]
				[-r RESOLUTION] [-f FRAMERATE] [-td TIME_DELAY]
				[-ip IPADDRESS] [-pt PORT] [-l LOGGING] [-op OPTIONS]

Runs WebGear VideoStreaming Server through terminal.

optional arguments:
  -h, --help            show this help message and exit
  -s SOURCE, --source SOURCE
                        Path to input source for CamGear API.
  -ep ENABLEPICAMERA, --enablePiCamera ENABLEPICAMERA
                        Sets the flag to access PiGear(if True) or otherwise
                        CamGear API respectively.
  -S STABILIZE, --stabilize STABILIZE
                        Enables/disables real-time video stabilization.
  -cn CAMERA_NUM, --camera_num CAMERA_NUM
                        Sets the camera module index that will be used by
                        PiGear API.
  -yt Y_TUBE, --y_tube Y_TUBE
                        Enables YouTube Mode in CamGear API.
  -b BACKEND, --backend BACKEND
                        Sets the backend of the video source in CamGear API.
  -cs COLORSPACE, --colorspace COLORSPACE
                        Sets the colorspace of the output video stream.
  -r RESOLUTION, --resolution RESOLUTION
                        Sets the resolution (width,height) for camera module
                        in PiGear API.
  -f FRAMERATE, --framerate FRAMERATE
                        Sets the framerate for camera module in PiGear API.
  -td TIME_DELAY, --time_delay TIME_DELAY  
                        Sets the time delay(in seconds) before start reading
                        the frames.
  -ip IPADDRESS, --ipaddress IPADDRESS
                        Uvicorn binds the socket to this ipaddress.
  -pt PORT, --port PORT
                        Uvicorn binds the socket to this port.
  -l LOGGING, --logging LOGGING
                        Enables/disables error logging, essential for
                        debugging.
  -op OPTIONS, --options OPTIONS
                        Sets the parameters supported by APIs(whichever being
                        accessed) to the input videostream, But make sure to
                        wrap your dict value in single or double quotes.
```


&nbsp; 

&nbsp;


## Advanced Usage

_Visit the following links:_


### [**A. Performance Tweaks**](https://github.com/abhiTronix/vidgear/wiki/Advanced-WebGear-API-Usage#a-performance-tweaks-racing_car)
* [A.1 Bare Minimum example with performance tweaks](https://github.com/abhiTronix/vidgear/wiki/Advanced-WebGear-API-Usage#a1-bare-minimum-example-with-performance-tweaks) 
### [**B. Routing Tables Customizations**](https://github.com/abhiTronix/vidgear/wiki/Advanced-WebGear-API-Usage#b-routing-tables-customizations-pen)
* [B.1 Using WebGear with Custom Mounting Points](https://github.com/abhiTronix/vidgear/wiki/Advanced-WebGear-API-Usage#b1-using-webgear-with-custom-mounting-points)
* [B.2 Using WebGear with Custom Webpages Routes](https://github.com/abhiTronix/vidgear/wiki/Advanced-WebGear-API-Usage#b2-using-webgear-with-custom-webpages-routes)
### [**C. Altering Data-Files**](https://github.com/abhiTronix/vidgear/wiki/Advanced-WebGear-API-Usage#c-altering-data-files-scissors)
* [C.1 Rules for Altering Data Files](https://github.com/abhiTronix/vidgear/wiki/Advanced-WebGear-API-Usage#c1-page_with_curl-rules-for-altering-data-files)
* [C.2 Rules for Altering Data Folders](https://github.com/abhiTronix/vidgear/wiki/Advanced-WebGear-API-Usage#c2-page_with_curl-rules-for-altering-data-folders)  
### [D. Bonus](https://github.com/abhiTronix/vidgear/wiki/Advanced-WebGear-API-Usage#d-bonus)
  * [D.1 Using WebGear API with the Raspberry Pi camera module](https://github.com/abhiTronix/vidgear/wiki/Advanced-WebGear-API-Usage#d1-using-webgear-api-with-the-raspberry-pi-camera-module)
  * [D.2 Using WebGear API with real-time Video Stabilization enabled](https://github.com/abhiTronix/vidgear/wiki/Advanced-WebGear-API-Usage#d2-using-webgear-api-with-real-time-video-stabilization-enabled)


&nbsp; 

&nbsp;

## Attributes and Parameters: :wrench: 


* ***WebGear provides a special internal wrapper around [VideoGear API](https://github.com/abhiTronix/vidgear/wiki/VideoGear#videogear-api) and [its attributes](https://github.com/abhiTronix/vidgear/wiki/VideoGear#video-stabilizer-specific-flags), which itself provides internal access to all parameters available with [PiGear API](PiGear#attributes-and-parameters) and [CamGear API](CamGear#attributes) based on which API is currently accessed.***

### WebGear specific parameters:

* ** **options**(_dict_) : can be used in addition, to pass *user-defined parameter* to WebGear API in the form of python dictionary. **Supported WebGear dictionary attributes are:**

  * **`custom_data_location`** _(string)_ : Can be used to change/alter [*default location*](#default-location) path to somewhere else. **Its usage is as follows:**

    ```python
    options = {"custom_data_location": "/home/foo/foo1"} #setdefault location to '/home/foo/foo1'
    ```

  * **`overwrite_default_files`** _(boolean)_ : Can be used to force trigger the [Auto-generation process](#auto-generation-process) to overwrite existing data-files. **Its usage is as follows:**

    ```python
    options = {"overwrite_default_files": True} #force trigger the Auto-generation process
    ```
    :warning: *Remember only [downloaded files](#auto-generation-process) will be overwritten in this process, and any other file/folder will NOT be affected/overwritten.*

  * **`frame_size_reduction`** _(int/float)_ : This attribute controls the size reduction _(in percentage)_ of the frame to be streamed on Server._ The value defaults to `20`, and must be no higher than `90` _(fastest, max compression, Barely Visible frame-size)_ and no lower than `0` _(slowest, no compression, Original frame-size)_. Its recommended value is between `40-60`. **Its usage is as follows:**

    ```python
    options = {"frame_size_reduction": 50} #frame-size will be reduced by 50%
    ```
 
  * #### JPEG Encoding Parameters:  
    In WebGear, the input video frames are first encoded into [**Motion JPEG (M-JPEG or MJPEG**)](https://en.wikipedia.org/wiki/Motion_JPEG) video compression format in which each video frame or interlaced field of a digital video sequence is compressed separately as a JPEG image, before sending onto a server. Therefore, WebGear API provides various attributes to have full control over JPEG encoding performance and quality, which are as follows:


    *  **`frame_jpeg_quality`** _(integer)_ : It controls the JPEG encoder quality and value varies from `0` to `100` (the higher is the better quality but performance will be lower). Its default value is `95`. **Its usage is as follows:**

       ```python
       options = {"frame_jpeg_quality": 80} #JPEG will be encoded at 80% quality.
       ```

    * **`frame_jpeg_optimize`** _(boolean)_ : It enables various JPEG compression optimizations such as Chroma subsampling, Quantization table, etc. Its default value is `False`. **Its usage is as follows:**

      ```python
      options = {"frame_jpeg_optimize": True} #JPEG optimizations are enabled.
      ```

    * **`frame_jpeg_progressive`** _(boolean)_ : It enables **Progressive** JPEG encoding instead of the **Baseline**.   Progressive Mode. Its default value is `False` means baseline mode. **Its usage is as follows:**

      ```python
      options = {"frame_jpeg_progressive": True} #Progressive JPEG encoding enabled.
      ```

    * **Usage:** The usage of these dictionary attribute can be seen in [this example].(https://github.com/abhiTronix/vidgear/wiki/Advanced-WebGear-API-Usage#a1-bare-minimum-example-with-performance-tweaks)

* **`logging`** (_boolean_) : set this flag to `enable/disable` logging, essential for debugging. Its default value is `False`.

&nbsp;