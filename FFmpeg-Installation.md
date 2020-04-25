<h1 align="center">
  <img src="https://abhitronix.github.io/img/vidgear/vidgear logo.svg" alt="VidGear Logo" width="50%"/>
</h1>

# Installing FFmpeg binaries for VidGear:

&nbsp;

### Table of content:

* [Linux System FFmpeg Installation](#linux-ffmpeg-installation)
* [Windows System FFmpeg Installation](#windows-ffmpeg-installation)
* [MacOS System FFmpeg Installation](#macos-ffmpeg-installation)


&nbsp;

&nbsp;

## Linux FFmpeg Installation

The WriteGear API supports ffmpeg's _Auto-Detection_ and _Manual Configuration_ methods on a Linux machine.

### A. Auto-Detection: (_Recommended Approach_)

* If WriteGear API did not receive any input from the user on parameter [**`custom_ffmpeg`**](https://github.com/abhiTronix/vidgear/wiki/WriteGear#parameters-and-attributes-wrench), then on Linux system, it tries to **auto-detects the required FFmpeg Installed binaries** through validation test that employs `subprocess` python module.

* **Installation**:bulb:: You can install easily install official FFmpeg according to your Linux Distro by following [this post ➶](https://www.tecmint.com/install-ffmpeg-in-linux/)


### B. Manual Configuration:
* You can also manually download the latest Linux Static Binaries(*based on your machine arch(x86/x64)*) from the link below:
  * **Linux Static Binaries:** [*http://johnvansickle.com/ffmpeg/*](http://johnvansickle.com/ffmpeg/)

* Then, you can easily specify the custom path to the folder containing FFmpeg executables(`for e.g 'ffmpeg/bin'`)  or path of `ffmpeg` executable itself to the [**`custom_ffmpeg`**](https://github.com/abhiTronix/vidgear/wiki/WriteGear#parameters-and-attributes-wrench) parameter of the WriteGear API.

* ***Warning: :warning: If binaries were not found at the manually specified path, `WriteGear` will disable the Compression Mode!***

&nbsp;

&nbsp; 

## Windows FFmpeg Installation

The WriteGear API supports ffmpeg's _Auto-Installation_ and _Manual Configuration_ methods on Windows systems only.

### A. Auto-Installation: (_Recommended Approach_)
  * If `WriteGear` receives no input from the user on parameter [**`custom_ffmpeg`**](https://github.com/abhiTronix/vidgear/wiki/WriteGear#parameters-and-attributes-wrench), then on Windows system, WriteGear **auto-downloads & auto-installs the required FFmpeg Static Binaries** according to your system requirements into the Temp directory(_for e.g. `C:\Temp`_) of your machine.

### Important: :warning:

* *The files downloaded to Temp directory (i.e. `C:\TEMP`), may get deleted if your machine shuts down or restarts.*

* *You can also provide a custom save path for auto-downloading **FFmpeg Static Binaries** through [`-ffmpeg_download_path`](https://github.com/abhiTronix/vidgear/wiki/Compression-Mode:-FFmpeg#2-supported-encoders-and-parameters) parameter.*

* *If binaries were found at the specified path, WriteGear automatically skips the auto-installation step.*

* ***Warning::warning: If binaries fail to download or extract or validate the required FFmpeg binaries during auto-installation, WriteGear API will auto-disable the Compression Mode and switches to [Non-Compression Mode](https://github.com/abhiTronix/vidgear/wiki/Non-Compression-Mode:-OpenCV)!***


### B. Manual Configuration:   
* You can also manually download the latest Windows Static Binaries(*based on your machine arch(x86/x64)*) from the link below:
   * **Windows Static Binaries:** [*http://ffmpeg.zeranoe.com/builds/*](http://ffmpeg.zeranoe.com/builds/)

* Then, you can easily provide the custom path to the folder containing FFmpeg executables(`for e.g 'C:/foo/Downloads/ffmpeg/bin'`) or path of `ffmpeg.exe` executable itself to the [**`custom_ffmpeg`**](https://github.com/abhiTronix/vidgear/wiki/WriteGear#parameters-and-attributes-wrench) parameter of the WriteGear API.

* ***Warning: :warning: If binaries were not found at the manually specified path, `WriteGear` will disable the Compression Mode!*** 

&nbsp;

&nbsp;

## MacOS FFmpeg Installation
The WriteGear API supports ffmpeg's _Auto-Detection_ and _Manual Configuration_ methods on a macOS machine.

### A. Auto-Detection: (_Recommended Approach_)

* If WriteGear API did not receive any input from the user on parameter [**`custom_ffmpeg`**](https://github.com/abhiTronix/vidgear/wiki/WriteGear#parameters-and-attributes-wrench), then on macOS system, it tries to **auto-detects the required FFmpeg Installed binaries** through validation test that employs `subprocess` python module.

* **Installation**:bulb:: You can easily install FFmpeg on your macOS machine by following [this tutorial ➶](https://trac.ffmpeg.org/wiki/CompilationGuide/macOS)

### B. Manual Configuration:

* You can also manually download the latest macOS Static Binaries(*only x64 Binaries*) from the link below:
  * **MacOS Static Binaries:** [*http://johnvansickle.com/ffmpeg/*](http://johnvansickle.com/ffmpeg/)

* Then, you can easily provide the custom path to the folder containing FFmpeg executables(`for e.g 'ffmpeg/bin'`) or path of `ffmpeg` executable itself to the [**`custom_ffmpeg`**](https://github.com/abhiTronix/vidgear/wiki/WriteGear#parameters-and-attributes-wrench) parameter of the WriteGear API.

* ***Warning: :warning: If binaries were not found at the manually specified path, `WriteGear` will disable the Compression Mode!***

   
&nbsp;

