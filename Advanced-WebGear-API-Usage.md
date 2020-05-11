<h1 align="center">
  <img src="https://abhitronix.github.io/img/vidgear/vidgear logo.svg" alt="VidGear Logo" width="50%"/>
</h1>


# Advanced WebGear API Usage

_This is a continuation of the [WebGear API](https://github.com/abhiTronix/vidgear/wiki/WebGear#webgear-api) wiki. Thereby, Its recommended to read the previous wiki to get familiarize yourself with this API and see [various requirements](https://github.com/abhiTronix/vidgear/wiki/WebGear#requirements) to run these advanced examples._

&nbsp;

&nbsp;

### Table of content:

* [**A. Performance Tweaks**](#a-performance-tweaks-racing_car)
  * [A.1 Bare Minimum example with performance tweaks](#a1-bare-minimum-example-with-performance-tweaks) 
* [**B. Routing Tables Customizations**](#b-routing-tables-customizations-pen)
  * [B.1 Using WebGear with Custom Mounting Points](#b1-using-webgear-with-custom-mounting-points)
  * [B.2 Using WebGear with Custom Webpages Routes](#b2-using-webgear-with-custom-webpages-routes)
* [**C. Altering Data-Files**](#c-altering-data-files-scissors)
  * [C.1 Rules for Altering Data Files](#c1-page_with_curl-rules-for-altering-data-files)
  * [C.2 Rules for Altering Data Folders](#c2-page_with_curl-rules-for-altering-data-folders)
* [**D. Bonus**](#d-bonus)
  * [D.1 Using WebGear API with the Raspberry Pi camera module](#d1-using-webgear-api-with-the-raspberry-pi-camera-module)
  * [D.2 Using WebGear API with real-time Video Stabilization enabled](#d2-using-webgear-api-with-real-time-video-stabilization-enabled)

&nbsp;

&nbsp;

## A. Performance Tweaks: :racing_car: 

_On running previous [bare-minimum example](https://github.com/abhiTronix/vidgear/wiki/WebGear#basic-usage-bare-minimum), you will notice a significant performance throttling, lag and frame drop in Output Stream on the browser._ 

To cope with this performance throttling, WebGear provides certain performance enhancement [dictionary attributes](https://github.com/abhiTronix/vidgear/wiki/WebGear#attributes-and-parameters-wrench) which are explained below:

* **`frame_size_reduction`**: _(int/float)_ _This attribute controls the size reduction(in percentage) of the frame to be streamed on Server._ Its value has the most significant effect on WebGear performance: More its value, smaller will be frame size and faster will be live streaming. The value defaults to `20`, and must be no higher than `90` _(fastest, max compression, Barely Visible frame-size)_ and no lower than `0` _(slowest, no compression, Original frame-size)_. Its recommended value is between `40-60`. **Its usage is as follows:**

  ```python
  options = {"frame_size_reduction": 50} #frame-size will be reduced by 50%
  ```
 
* #### JPEG Encoding Parameters:  
  In WebGear, the input video frames are first encoded into [**Motion JPEG (M-JPEG or MJPEG**)](https://en.wikipedia.org/wiki/Motion_JPEG) compression format, in which each video frame or interlaced field of a digital video sequence is compressed separately as a JPEG image, before sending onto a server. Therefore, WebGear API provides various attributes to have full control over JPEG encoding performance and quality, which are as follows:

  *  **`frame_jpeg_quality`**: _(int)_ _It controls the JPEG encoder quality._ Its value varies from `0` to `100` (the higher is the better quality but performance will be lower). Its default value is `95`. **Its usage is as follows:**

     ```python
     options = {"frame_jpeg_quality": 80} #JPEG will be encoded at 80% quality.
     ```

  * **`frame_jpeg_optimize`**: _(bool)_ _It enables various JPEG compression optimizations such as Chroma subsampling, Quantization table, etc._ These optimizations based on JPEG libs which are used while compiling OpenCV binaries and recent versions of OpenCV uses [TurboJPEG library](https://libjpeg-turbo.org/) which is highly recommended for performance output. Its default value is `False`. **Its usage is as follows:**

    ```python
    options = {"frame_jpeg_optimize": True} #JPEG optimizations are enabled.
    ```

  * **`frame_jpeg_progressive`**: _(bool)_ _It enables **Progressive** JPEG encoding instead of the **Baseline**._   Progressive Mode, displays an image in such a way that it shows a blurry/low-quality photo in its entirety, and then becomes clearer as the image downloads, whereas in Baseline Mode, an image created using the JPEG compression algorithm that will start to display the image as the data is made available, line by line. Progressive Mode, can drastically improve the performance in WebGear but at the expense of additional CPU load, thereby suitable for powerful systems only. Its default value is `False` means baseline mode. **Its usage is as follows:**


    ```python
    options = {"frame_jpeg_progressive": True} #Progressive JPEG encoding enabled.
    ```

&nbsp;

### A.1 Bare Minimum example with performance tweaks:

<p align="center">
  <img src="https://github.com/abhiTronix/Imbakup/raw/master/Images/webgear.gif" alt="WebGear in action!" width=120%/>
  <br>
  <sub><i>WebGear Video Server at <a href="http://0.0.0.0:8000/" title="default address">http://0.0.0.0:8000/</a> address.</i></sub>
</p>

#### Let's implement these performance tweaks we discussed above in our bare-minimum example:

```python
# import required libraries
import uvicorn
from vidgear.gears.asyncio import WebGear

#various performance tweaks
options = {"frame_size_reduction": 40, "frame_jpeg_quality": 80, "frame_jpeg_optimize": True, "frame_jpeg_progressive": False}

#initialize WebGear app  
web = WebGear(source = "foo.mp4", logging = True, **options)

#run this app on Uvicorn server at address http://0.0.0.0:8000/
uvicorn.run(web(), host='0.0.0.0', port=8000)

#close app safely
web.shutdown()
```

#### Terminal Command:

**You can also run this example directly through the terminal with the following command:**

---

***:warning: Warning: If you're using `--options/-op` flag then kindly wrap your dictionary value in single `''` or double `""` quotes as following***

---

```sh. 

python3 -m vidgear.gears.asyncio --source test.avi --logging True --options '{"frame_size_reduction": 50, "frame_jpeg_quality": 80, "frame_jpeg_optimize": True, "frame_jpeg_progressive": False}'

```

**which can be accessed on any browser on the network at [`http://0.0.0.0:8000/`](http://0.0.0.0:8000/).**

&nbsp;

&nbsp;

## B. Routing Tables Customizations: :pen:

_If you want to add your own files with new functionality, then you can employ WebGear's `routes` global variable, that provides us the freedom to easily tweak Routing Tables according to our applications._

---

**_:warning: Warning: You are free to append new routes but DO NOT attempt to modify/delete the original routes. Otherwise, it will result in a `Runtime` error._**

---

&nbsp; 

### B.1 Using WebGear with Custom Mounting Points

**You can add your own mounting points where additional files located as follows:**

```python
#import libs
import uvicorn
from starlette.routing import Mount
from starlette.staticfiles import StaticFiles
from vidgear.gears.asyncio import WebGear

#various performance tweaks
options = {"frame_size_reduction": 40, "frame_jpeg_quality": 80, "frame_jpeg_optimize": True, "frame_jpeg_progressive": False}

#initialize WebGear app  
web = WebGear(source = "foo.mp4", logging = True, **options) #enable source i.e. `test.mp4` and enable `logging` for debugging 

#append new route i.e. mount another folder called `test` located at `/home/foo/.vidgear/test` directory
web.routes.append(Mount('/test', app=StaticFiles(directory='/home/foo/.vidgear/test'), name="test")) 

#run this app on Uvicorn server at address http://0.0.0.0:8000/
uvicorn.run(web(), host='0.0.0.0', port=8000)

#close app safely
web.shutdown()
```

**Then you can use this folder in your HTML page, to host data-files. For example, if we have jQuery script `jquery-3.3.1.slim.min.js` in this folder and  want to integrate it, then, we can do something like this:**


```html
<script src="{{ url_for('test', path='jquery-3.3.1.slim.min.js') }}"></script>
```

&nbsp;

### B.2 Using WebGear with Custom Webpages Routes

_With Webgear's flexible API, you can even add your own HTML webpage without any extra efforts._

**Let's suppose we want to add a simple `hello world` webpage to our server, so we can create a bare-minimum `hello.html` file with HTML code as follows:**
```html
<html>
<header><title>This is Hello world page</title></header>
<body>
<h1>Hello World</h1>
<p>how ya doing?</p>
</body>
</html>
``` 
 
**Then in our application code, we can integrate this webpage as follows:**

```python
#import libs
import uvicorn, asyncio
from starlette.templating import Jinja2Templates
from starlette.routing import Route
from vidgear.gears.asyncio import WebGear

#Build out Jinja2 template render at `/home/foo/.vidgear/custom_template` path in which our `hello.html` file is located
template = Jinja2Templates(directory='/home/foo/.vidgear/custom_template')

#render and return our webpage template
async def hello_world(request):
    page = "hello.html"
    context = {"request": request}
    return template.TemplateResponse(page, context)

#add various performance tweaks as usual
options = {"frame_size_reduction": 40, "frame_jpeg_quality": 80, "frame_jpeg_optimize": True, "frame_jpeg_progressive": False}

#initialize WebGear app with a valid source
web = WebGear(source = "/home/foo/foo1.mp4", logging = True, **options) #enable source i.e. `test.mp4` and enable `logging` for debugging 

#append new route to point our rendered webpage 
web.routes.append(Route('/hello', endpoint=hello_world)) 

#run this app on Uvicorn server at address http://0.0.0.0:8000/
uvicorn.run(web(), host='0.0.0.0', port=8000)

#close app safely
web.shutdown()
```
**And that's all, Now you can see output at [`http://0.0.0.0:8000/hello`](http://0.0.0.0:8000/hello) address.**

&nbsp;

&nbsp;

## C. Altering Data-Files: :scissors: 
_WebGear gives us complete freedom of altering data files generated in [**Auto-Generation Process**](https://github.com/abhiTronix/vidgear/wiki/WebGear#auto-generation-process)_, **But you've to  keep the following rules in mind:**

### C.1 :page_with_curl: Rules for Altering Data Files:
  
* You allowed to alter/change code in all existing [default downloaded files](https://github.com/abhiTronix/vidgear/wiki/WebGear#auto-generation-process) at your convenience without any restrictions.
* You allowed to delete/rename all existing data files except ***remember NOT to delete/rename three critical data-files i.e `index.html`, `404.html` & `500.html` present in `templates` folder at the [default location](https://github.com/abhiTronix/vidgear/wiki/WebGear#default-location), otherwise, it will trigger [Auto-generation process](https://github.com/abhiTronix/vidgear/wiki/WebGear#auto-generation-process), and it will overwrite the existing files with Server ones.***
* You're allowed to add your own additional `.html`, `.css`, `.js`, etc. files in the respective folders at the [**default location**](https://github.com/abhiTronix/vidgear/wiki/WebGear#default-location) and [custom Mounted Data folders](#b1-using-webgear-with-custom-mounting-points).

### C.2 :page_with_curl: Rules for Altering Data Folders:  
  
* You're allowed to add/mount any number of additional folder as shown in [this example above](#b1-using-webgear-with-custom-mounting-points).
* You're allowed to delete/rename existing folders at the [**default location**](https://github.com/abhiTronix/vidgear/wiki/WebGear#default-location) except ***remember NOT to delete/rename `templates` folder where critical data-files i.e `index.html`, `404.html` & `500.html` are located, otherwise, it will trigger [Auto-generation process](https://github.com/abhiTronix/vidgear/wiki/WebGear#auto-generation-process).***

&nbsp;


&nbsp;


## D. Bonus

_Because of WebGear API's flexible internal wapper, it can easily access any parameter of [VideoGear](#videogear), [CamGear](#camgear), and [PiGear](#pigear) videocapture APIs._

### D.1 Using WebGear API with the Raspberry Pi camera module:
 
**Here's a bare-minimum example of using WebGear API with the Raspberry Pi camera module while tweaking its various properties in just one-liner:**


```python
#import libs
import uvicorn
from vidgear.gears.asyncio import WebGear

#various webgear performance and Rasbperry camera tweaks  
options = {"frame_size_reduction": 40, "frame_jpeg_quality": 80, "frame_jpeg_optimize": True, "frame_jpeg_progressive": False, "hflip": True, "exposure_mode": "auto", "iso": 800, "exposure_compensation": 15, "awb_mode": "horizon", "sensor_mode": 0}

#initialize WebGear app  
web = WebGear(enablePiCamera = True, resolution=(640, 480), framerate=60, logging = True, **options)

#run this app on Uvicorn server at address http://0.0.0.0:8000/
uvicorn.run(web(), host='0.0.0.0', port=8000)

#close app safely
web.shutdown()
```

&nbsp;

### D.2 Using WebGear API with real-time Video Stabilization enabled:
 
**Here's an example of using WebGear API with the real-time Video Stabilization turned ON:**


```python
#import libs
import uvicorn
from vidgear.gears.asyncio import WebGear

#various webgear performance tweaks  
options = {"frame_size_reduction": 40, "frame_jpeg_quality": 80, "frame_jpeg_optimize": True, "frame_jpeg_progressive": False}

#initialize WebGear app  with a raw source and enable video stabilization(`stabilize = True`)
web = WebGear(source = "foo.mp4", stabilize = True, logging = True, **options)

#run this app on Uvicorn server at address http://0.0.0.0:8000/
uvicorn.run(web(), host='0.0.0.0', port=8000)

#close app safely
web.shutdown()
```

&nbsp;
 