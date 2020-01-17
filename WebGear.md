<h1 align="center">
  <img src="https://abhitronix.github.io/img/vidgear/vidgear logo.svg" alt="VidGear Logo" width="50%"/>
</h1>

# WebGear API

**WebGear is a powerful [ASGI](https://asgi.readthedocs.io/en/latest/) Video-streamer API**, _that is built upon [Starlette](https://www.starlette.io/) - a lightweight ASGI framework/toolkit, which is ideal for building high-performance asyncio services._ 


WebGear API **provides a flexible but robust asyncio wrapper around [Starlette](https://www.starlette.io/) ASGI application and can easily access its various components independently.** Thereby providing it the ability to interact with the Starlette's ecosystem of shared middleware and mountable applications & seamless access to its various [Response classes](https://www.starlette.io/responses/), [Routing tables](https://www.starlette.io/routing/), [Static Files](https://www.starlette.io/staticfiles/), [Templating engine(with Jinja2)](https://www.starlette.io/templates/), etc. 

In simple words, WebGear **acts as robust Live Video Streaming Server that can stream live video frames to any web browser on a network in real-time.** It addition to this, WebGear **provides a special internal wrapper around [VideoGear API](https://github.com/abhiTronix/vidgear/wiki/VideoGear#videogear-api)**, which itself provides internal access to both [CamGear](CamGear) and [PiGear](PiGear) APIs thereby granting it exclusive power for streaming frames incoming from any device/source. Also on the plus side, since WebGear has access to all functions of [VideoGear](https://github.com/abhiTronix/vidgear/wiki/VideoGear#videogear-api) API, therefore it **can [stabilize](https://github.com/abhiTronix/vidgear/wiki/VideoGear#2-using-real-time-video-stabilizer-) video frames even while streaming live.**

&nbsp; 

---

### Important :warning:

* **WebGear API will only available for Python 3.6 and above versions.**  
* **WebGear API as of now only available with the [Testing Branch](https://github.com/abhiTronix/vidgear#option-3-clone-the-repository) only.**
----

&nbsp; 

## Data-Files Auto-Generation:

On initializing WebGear API, it automatically checks for three critical data-files i.e `index.html`, `404.html` & `500.html` in `templates` folder at the [*default location*](#default-location):
* **If data-files found:** it will proceed normally for instantiating the Starlette application.
* **If data-files not found:** it will trigger the [**Auto-Generation process**](#auto-generation-process)

### Default Location:
* The _default location_ is the path of the directory where data files/folders are downloaded/generated/stored.
* By default, the `.vidgear` the folder at the home directory of your machine _(for e.g `/home/foo/.vidgear` on Linux)_ serves as the _default location_.
* But, You can also use WebGear's [`'custom_data_location'`]() dictionary attribute to change/alter *default location* path to somewhere else.
* **Tip:bulb:** You can turn [`logging=True`]() in WebGear during initialization to see the selected _default location_, which will be something like this(on a Linux machine):
  ```sh
  WebGear :: DEBUG :: `/home/foo/.vidgear` is the default location for saving WebGear data-files.
  ```

### Auto-Generation process:
* On the first run, WebGear API creates `templates` and `static` folders along with `js`, `css`, `img` sub-folders at the [*default location*](#default-location)  
* Thereby, the default data files will be downloaded from [**Github Server**](https://github.com/abhiTronix/webgear_data)  in respective folders in the following order:

```sh

    ├── static
    │   ├── css
    │   │   ├── bootstrap.min.css
    │   │   └── cover.css
    │   ├── img
    │   │   └── favicon-32x32.png
    │   └── js
    │       ├── bootstrap.min.js
    │       ├── jquery-3.4.1.slim.min.js
    │       └── popper.min.js
    └── templates
        ├── 404.html
        ├── 500.html
        ├── base.html
        └── index.html

```
* Finally these downloaded files thereby are verified for errors and API proceeds for instantiating the Starlette application normally.

* **Tip:bulb:** You can also force trigger the Auto-generation process to overwrite existing data-files using [`'overwrite_default_files'`]() dictionary attribute. **Remember only downloaded files(given above) will be overwritten in this process, and any other file will NOT be affected.**


&nbsp; 

## Importing

You can import WebGear as follows:
```python
from vidgear.gears import WebGear
```

&nbsp; 

## Outputs

_The WebGear API by default uses simple & elegant **Bootstrap's [Cover template](https://github.com/twbs/bootstrap/blob/master/site/content/docs/4.3/examples/cover/index.html), by [@mdo](https://twitter.com/mdo)**_, **which looks something like this:**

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

**:warning: Warning:** _If [`logging`]() is enabled and an error occurs, then instead of displaying this 500 handler, WebGear will respond with a traceback response._

<h1 align="center">
  <img src="https://github.com/abhiTronix/Imbakup/raw/master/Images/web3.jpg" alt="VidGear Logo" width="60%"/>
</h1>

&nbsp; 

# Usage:


## Requirements

* **Clone and install the testing branch as follows:**
  ```sh
  git clone https://github.com/abhiTronix/vidgear.git
  cd vidgear
  git checkout testing
  sudo pip3 install .
  cd
  ```

* **ASGI Server:** You'll also need to install an ASGI [`uvicorn`](http://www.uvicorn.org/) Server to run following WebGear usage examples, it can be done as follows: 
  ```sh
  pip3 install uvicorn
  ```
  But you can also use other ASGI server such as [`daphne`](https://github.com/django/daphne/), or [`hypercorn`](https://pgjones.gitlab.io/hypercorn/).

&nbsp;
 
## Basic Usage: (Bare-Minimum)

### A. Programmatically:
You can access and run WebGear VideoStreamer Server programmatically in your python script in just a few lines of code  as follows:
```python
#import libs
import uvicorn
from vidgear.gears import WebGear

#initialize WebGear app  
web = WebGear(source = "test.mp4")
#run this app on Uvicorn server
uvicorn.run(web(), host='0.0.0.0', port=8000)
```
That's all. Now, just run that, and a live video stream can be accessed on any browser at [`http://0.0.0.0:8000/`](http://0.0.0.0:8000/) address.

### B. From Terminal command line:

_You can access and run WebGear Server directly from the terminal command line, but **make sure your `PYTHON_PATH` is set to python 3.6+ versions only.**_

* **Basic Command:** The following command will run a WebGear VideoStreamer server at [`http://0.0.0.0:8000/`](http://0.0.0.0:8000/):
  ```sh
  python3 -m vidgear.gears --source test.avi 

  ```
  which can be accessed on any browser on the network.

* **Advanced:** You can run `help` command to see all the advanced settings with `python3 -m vidgear.gears -h` command you'll see the following output:


  **:warning: Warning: If you're using `--options/-op` flag then kindly wrap your dictionary value in single `''` or double `""` quotes as shown in [this example](#terminal-command).**

```sh
usage: python -m vidgear.gears [-h] [-s SOURCE] [-ep ENABLEPICAMERA] [-S STABILIZE]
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

# Advanced Usage:

## A. Performance Tweaks: :racing_car: 

_On running bare-minimum example, you will notice a significant performance throttling, lag and frame drop in Output Stream on the browser._ **To cope with this, WebGear provides certain performance enhancement [dictionary attributes]() which are explained below:**

* **`frame_size_reduction`**: _(int/float)_ _This attribute controls the size reduction(in percentage) of the frame to be streamed on Server._ Its value has the most significant effect on WebGear performance: More its value, smaller will be frame size and faster will be live streaming. Its value can be between `0-90`, where `0` means no reduction, while `90` means the output frame size will only be 10% of the original, and the recommended value is `40`. **Its usage is as follows:**

  ```python
  options = {"frame_size_reduction": 50} #frame-size will be reduced by 50%
  ```
 
* **JPEG Encoding Parameters:**  In WebGear, the input video frames are first encoded into [**Motion JPEG (M-JPEG or MJPEG**)](https://en.wikipedia.org/wiki/Motion_JPEG) format,  i.e. a video compression format in which each video frame or interlaced field of a digital video sequence is compressed separately as a JPEG image, before sending onto server. Therefore, WebGear API provides various attributes to have full control over JPEG encoding performance and quality, which are as follows:

  *  **`frame_jpeg_quality`**: _(int)_ _It controls the JPEG encoder quality._ Its value varies from `0` to `100` (the higher is the better quality but performance will be lower). Its default value is `95`. **Its usage is as follows:**

     ```python
     options = {"frame_jpeg_quality": 80} #JPEG will be encoded at 80% quality.
     ```

  * **`frame_jpeg_optimize`**: _(bool)_ It enables various JPEG compression optimizations such as Chroma subsampling, Quantization table, etc. These optimizations based on JPEG libs used while compiling OpenCV, recent versions of OpenCV uses TurboJPEG lib which is recommended for higher performance. Its default value is `False`. **Its usage is as follows:**

    ```python
    options = {"frame_jpeg_optimize": True} #JPEG optimizations are enabled.
    ```

  * **`frame_jpeg_progressive`**: _(bool)_ It enables **Progressive** JPEG encoding instead of the **Baseline**.   Progressive Mode, displays an image in such a way that it shows a blurry/low-quality photo in its entirety, and then becomes clearer as the image downloads, whereas in Baseline Mode, an image created using the JPEG compression algorithm that will start to display the image as the data is made available, line by line. Progressive Mode, can drastically improve the performance in WebGear but at the expense of additional CPU load, thereby suitable for powerful systems only. Its default value is `False` means baseline mode. **Its usage is as follows:**


    ```python
    options = {"frame_jpeg_progressive": True} #Progressive JPEG encoding enabled.
    ```
&nbsp;

### A.1 Bare Minimum example with performance tweaks:

```python
#import libs
import uvicorn
from vidgear.gears import WebGear

#various performance tweaks
options = {"frame_size_reduction": 50, "frame_jpeg_quality": 80, "frame_jpeg_optimize": True, "frame_jpeg_progressive": False}

#initialize WebGear app  
web = WebGear(source = "test.mp4", logging = True, **options)
#run this app on Uvicorn server
uvicorn.run(web(), host='0.0.0.0', port=8000)
```

#### Terminal Command:
You can also run this command directly through the terminal with the following command:

**:warning: Warning: If you're using `--options/-op` flag then kindly wrap your dictionary value in single `''` or double `""` quotes as follows:**

```sh. 

python3 -m vidgear.gears --source test.avi --logging True --options '{"frame_size_reduction": 50, "frame_jpeg_quality": 80, "frame_jpeg_optimize": True, "frame_jpeg_progressive": False}'

```

which can be accessed on any browser on the network at [`http://0.0.0.0:8000/`](http://0.0.0.0:8000/).

&nbsp;


## B. Routing Tables Customizations: :pen:

_If you want to add your own files with new functionality, then you can employ WebGear's `routes` global variable, that provides us the freedom to easily tweak Routing Tables according to our applications._ 

### B.1 Using WebGear with Custom Mounting Points

You can add your own mounting points where additional files located as follows:

```python
#import libs
import uvicorn
from starlette.routing import Mount
from starlette.staticfiles import StaticFiles
from vidgear.gears import WebGear

#various performance tweaks
options = {"frame_size_reduction": 50, "frame_jpeg_quality": 80, "frame_jpeg_optimize": True, "frame_jpeg_progressive": False}

#initialize WebGear app  
web = WebGear(source = "test.mp4", logging = True, **options) #enable source i.e. `test.mp4` and enable `logging` for debugging 

#modify route
web.routes.append(Mount('/test', app=StaticFiles(directory='/home/foo/.vidgear/test'), name="test")) #mount another folder called `test` located at `/home/foo/.vidgear/test`

#run this app on Uvicorn server
uvicorn.run(web(), host='0.0.0.0', port=8000)
```


_Then you can use this folder in your HTML page, to host data-files. For example, if we have jQuery script `jquery-3.3.1.slim.min.js` in this folder and  want to integrate it, then, we can do something like this:_


```html
<script src="{{ url_for('test', path='jquery-3.3.1.slim.min.js') }}"></script>
```


&nbsp;


### B.1 Using WebGear with Custom Webpages Routes

_With Webgear's flexible API, you can even add your own HTML webpage without any extra efforts._

Let's suppose we want to add a simple `hello world` webpage to our server, so we can create a bare-minimum `hello.html` file with HTML code as follows:
```html
<html>
<header><title>This is Hello world page</title></header>
<body>
<h1>Hello World</h1>
<p>how ya doing?</p>
</body>
</html>
``` 
 
Then in our application code, we can integrate this webpage as follows:

```python
#import libs
import uvicorn, asyncio
from starlette.templating import Jinja2Templates
from starlette.routing import Route
from vidgear.gears import WebGear

#Build out Jinja2 template render at `/home/foo/.vidgear/custom_template` path in which our `hello.html` file is located
template = Jinja2Templates(directory='/home/foo/.vidgear/custom_template')

#render and return our webpage template
async def hello_world(request):
    page = "hello.html"
    context = {"request": request}
    return template.TemplateResponse(page, context)

#add various performance tweaks as usual
options = {"frame_size_reduction": 50, "frame_jpeg_quality": 80, "frame_jpeg_optimize": True, "frame_jpeg_progressive": False}

#initialize WebGear app  
web = WebGear(source = "/home/abhishek/vidtest/r.mp4", logging = True, **options) #enable source i.e. `test.mp4` and enable `logging` for debugging 

#modify route to point our rendered webpage 
web.routes.append(Route('/hello', endpoint=hello_world)) 

#run this app on Uvicorn server
uvicorn.run(web(), host='0.0.0.0', port=8000)
```
And that's all, Now you can see output at [`http://0.0.0.0:8000/hello`](http://0.0.0.0:8000/hello) address.

&nbsp;

## C. Altering Data-Files:
WebGear gives us complete freedom of altering data files generated in Auto-Generation Process, **But you've to  keep the following rules in mind:**

* **:page_with_curl: Rules for Altering Data Files:**  
  * You allowed to alter/change code in all existing [default downloaded files](#auto-generation-process) at your convenience without any restrictions.
  * You allowed to delete/rename all existing data files except ***remember NOT to delete/rename three critical data-files i.e `index.html`, `404.html` & `500.html` present in `templates` folder at the [default location](#default-location), otherwise, it will trigger [Auto-generation process](#auto-generation-process), and it will overwrite the existing files with Server ones.***
  * You're allowed to add your own additional `.html`, `.css`, `.js`, etc. files in the respective folders at the [**default location**](#default-location) and [custom Mounted Data folders]().

* **:page_with_curl: Rules for Altering Data Folders:**  
  * You're allowed to add/mount any number of additional folder as shown in [this example above]().
  * You're allowed to delete/rename existing folders at the [**default location**](#default-location) except ***remember NOT to delete/rename `templates` folder where critical data-files i.e `index.html`, `404.html` & `500.html` are located, otherwise, it will trigger [Auto-generation process](#auto-generation-process).***

&nbsp;

