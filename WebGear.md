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
* **WebGear API as of now, is available at [Testing Branch](https://github.com/abhiTronix/vidgear#option-3-clone-the-repository) only.**
----

&nbsp; 

## Data-Files Auto-Generation:

On initializing WebGear API, it automatically checks for three critical data-files i.e `index.html`, `404.html` & `500.html` in `templates` folder at the [*default location*](#default-location):
* **If data-files found:** it will proceed normally for instantiating the Starlette application.
* **If data-files not found:** it will trigger the [**Auto-Generation process**](#auto-generation-process)

### Default Location:
* The _default location_ is the path of the directory where data files/folders are generated.
* By default, the `.vidgear` folder at the home directory of your machine _(for e.g `/home/foo/.vidgear` on Linux)_ serves as the _default location_.
* But, You can also use WebGear's [`'custom_data_location'`]() dictionary attribute to change/alter *default location* path to somewhere else.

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


&nbsp; 

## Importing:

You can import WebGear as follows:
```python
from vidgear.gears import WebGear
```




&nbsp; 

* **Customization:** 
  * You can put your own `.html`, `.css`, `.js`, etc. files at the respective folders at the **default location directory** created in auto-generation step.
  * You can also delete, move, alter existing default files at your will. But **remember NOT to delete/rename three critical data-files i.e `index.html`, `404.html` & `500.html` present at the default location directory**, otherwise, auto-generation will be triggered and it will overwrite the existing downloaded files(given above).
  * You can also add additional folders or sub-folders to the **default path directory** as shown in [this example](). 
  *  **Tip:bulb:** If you want to revert to default data-files, then you can also force trigger **Auto-generation step** to overwrite existing datafiles using [`'overwrite_default_files'`]() dictionary attribute anytime. **Remember this attribute will ONLY affect the downloaded files(given above), any other file will NOT be altered/overwritten.**


