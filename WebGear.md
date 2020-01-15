<h1 align="center">
  <img src="https://abhitronix.github.io/img/vidgear/vidgear logo.svg" alt="VidGear Logo" width="50%"/>
</h1>

# WebGear API

**WebGear API  is a powerful [ASGI](https://asgi.readthedocs.io/en/latest/) Video-streamer API**, _that is built upon [Starlette](https://www.starlette.io/) - a lightweight ASGI framework/toolkit, which is ideal for building high-performance asyncio services._ 


WebGear API **provides a flexible but robust asyncio wrapper around [Starlette](https://www.starlette.io/) ASGI application and can easily access its various components independently.** Thereby providing it the ability to interact with the Starlette's ecosystem of shared middleware and mountable applications & seamless access to its various [Response classes](https://www.starlette.io/responses/), [Routing tables](https://www.starlette.io/routing/), [Static Files](https://www.starlette.io/staticfiles/), [Templating engine(with Jinja2)](https://www.starlette.io/templates/), etc. 

In simple words, WebGear **acts as robust Live Video Streaming Server that can stream live video frames to any web browser on a network in real-time.** It addition to this, WebGear **provides a special internal wrapper around [VideoGear API](https://github.com/abhiTronix/vidgear/wiki/VideoGear#videogear-api)**, which itself provides internal access to both [CamGear](CamGear) and [PiGear](PiGear) APIs thereby granting it exclusive power for streaming frames incoming from any device/source. Also on the plus side, since WebGear has access to all functions of [VideoGear](https://github.com/abhiTronix/vidgear/wiki/VideoGear#videogear-api) API, therefore it **can [stabilize](https://github.com/abhiTronix/vidgear/wiki/VideoGear#2-using-real-time-video-stabilizer-) video frames even while streaming live.**

&nbsp; 

### Important Notes: :warning:

* **On initializing, WebGear automatically checks for three critical template data-files i.e `index.html`, `404.html` & `500.html` at the default location directory** (_i.e home directory of your machine in the `.vidgear` folder (for e.g `/home/foo/.vidgear` on Linux)_):
  * **If files found**, it will proceed normally
  * **If files not found**, it will trigger the **default data-files auto-generation** step, explained below:

* **In Data-Files Auto-generation Step:**
  * On the first run, _WebGear create `templates` and `static` folders along with `js`, `css`, `img` sub-folders at the **default location directory**_  
  * _Then, the default data-files will be downloaded from dedicated [**Github server**](https://github.com/abhiTronix/webgear_data) and thereby is validated and stored in respective folders._
  * **The default files that will be downloaded are as follows:**
    ```sh
    Auto-generation Data-Files
    |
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
  * **Tip:bulb:** _You can also use [`'custom_data_location'`]() dictionary attribute to change/alter **default location directory** path to somewhere else._

* **Customization:** 
  * You can put your own `.html`, `.css`, `.js`, etc. files at the respective folders at the **default location directory** created in auto-generation step.
  * You can also delete, move, alter existing default files at your will. But **remember NOT to delete/rename three critical data-files i.e `index.html`, `404.html` & `500.html` present at the default location directory**, otherwise, auto-generation will be triggered and it will overwrite the existing downloaded files(given above).
  * You can also add additional folders or sub-folders to the **default path directory** as shown in [this example](). 
  *  **Tip:bulb:** If you want to revert to default data-files, then you can also force trigger **Auto-generation step** to overwrite existing datafiles using [`'overwrite_default_files'`]() dictionary attribute anytime. **Remember this attribute will ONLY affect the downloaded files(given above), any other file will NOT be altered/overwritten.**



&nbsp; 

## Importing:

You can import WebGear as follows:
```python
from vidgear.gears import WebGear
```

&nbsp; 