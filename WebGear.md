<h1 align="center">
  <img src="https://abhitronix.github.io/img/vidgear/vidgear logo.svg" alt="VidGear Logo" width="50%"/>
</h1>

# WebGear API

**WebGear API  is a powerful [ASGI](https://asgi.readthedocs.io/en/latest/) Video-streamer API**, _that is built upon [Starlette](https://www.starlette.io/) - a lightweight ASGI framework/toolkit, which is ideal for building high-performance asyncio services._ 


WebGear API **provides a flexible but robust asyncio wrapper around [Starlette](https://www.starlette.io/) ASGI application and can easily access its various components independently.** Thereby providing it the ability to interact with the Starlette's ecosystem of shared middleware and mountable applications & seamless access to its various [Response classes](https://www.starlette.io/responses/), [Routing tables](https://www.starlette.io/routing/), [Static Files](https://www.starlette.io/staticfiles/), [Templating engine(with Jinja2)](https://www.starlette.io/templates/), etc. 

In simple words, WebGear **acts as robust Live Video Streaming Server that can stream live video frames to any web browser on a network in real-time.** It addition to this, WebGear **provides a special internal wrapper around [VideoGear API](https://github.com/abhiTronix/vidgear/wiki/VideoGear#videogear-api)**, which itself provides internal access to both [CamGear](CamGear) and [PiGear](PiGear) APIs thereby granting it exclusive power for streaming frames incoming from any device/source. Also on the plus side, since WebGear has access to all functions of [VideoGear](https://github.com/abhiTronix/vidgear/wiki/VideoGear#videogear-api) API, therefore it **can [stabilize](https://github.com/abhiTronix/vidgear/wiki/VideoGear#2-using-real-time-video-stabilizer-) video frames even while streaming live.**

