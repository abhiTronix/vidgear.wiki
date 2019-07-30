<h1 align="center">
  <img src="https://abhitronix.github.io/img/vidgear/vidgear logo.svg" alt="VidGear Logo" width="50%"/>
</h1>

# Installing FFmpeg binaries for VidGear:

### Table of content:

* [Linux System FFmpeg Installation](#linux-ffmpeg-installation)
* [Windows System FFmpeg Installation](#windows-ffmpeg-installation)
* [MacOS System FFmpeg Installation](#macos-ffmpeg-installation)
---

***Warning: :warning: If binaries were not found at the manually specified path, `WriteGear` class will disable the Compression Mode!***

---

&nbsp;

## Linux FFmpeg Installation
   VidGear's [**`WriteGear`**](https://github.com/abhiTronix/vidgear/wiki/WriteGear) supports both **FFmpeg Manual Configuration and Auto-Detection on Linux machine**.

### Auto-Detection: (Recommended)
  * If `WriteGear` API receives no input from the user on parameter [**`custom_ffmpeg`**](https://github.com/abhiTronix/vidgear/wiki/WriteGear#parameters-and-attributes-wrench), then on Linux OS, it auto-detects the required FFmpeg installation through validation test that search for `ffmpeg` using subprocess python module.

  * **You can install easily install official FFmpeg according to your Linux Distro by following [this latest Blog post](https://www.tecmint.com/install-ffmpeg-in-linux/)**


### B.  A. Manual Configuration:

   * To manually download the latest Linux Static Binaries(*Based on BitMode(x86/x64)*) from below:

      * **Linux Static Binaries:** [*http://johnvansickle.com/ffmpeg/*](http://johnvansickle.com/ffmpeg/)
 
   * Then, You can provide the path to the folder (`For e.g FFmpeg/bin`) containing `ffmpeg` executables or path of `ffmpeg` executables directly to the [**`custom_ffmpeg`**](https://github.com/abhiTronix/vidgear/wiki/WriteGear#parameters-and-attributes-wrench) parameter of WriteGear Class.


&nbsp; 

## Windows FFmpeg Installation

**The WriteGear API supports ffmpeg's `Auto-Installation` and `Manual Configuration` methods on Windows systems only.**
 
### A. Auto-Installation: (_Recommended Approach_)
  * If `WriteGear` receives no input from the user on parameter [**`custom_ffmpeg`**](https://github.com/abhiTronix/vidgear/wiki/WriteGear#parameters-and-attributes-wrench), then on Windows system, WriteGear auto-installs the required FFmpeg Static Binaries according to your system requirements into the temp directory(i.e. `C:\TEMP`).

### Important: :warning:

* *The files downloaded to Temp directory (i.e. `C:\TEMP`), may get deleted if your machine shutsdown or restarts.*

* *You can also provide a custom save path for auto-downloading **FFmpeg Static Binaries** through [`-ffmpeg_download_path`](https://github.com/abhiTronix/vidgear/wiki/Compression-Mode:-FFmpeg#2-supported-encoders-and-parameters) parameter.*

* *If binaries were found at the specified path, WriteGear automatically skips the auto-installation step.*

* *If binaries fail to download or extract the required FFmpeg binaries during auto-installation, WriteGear API will auto-disable the Compression Mode!*


### B. Manual Configuration:   
* You can also manually download the latest Windows Static Binaries(*based on your machine arch(x86/x64)*) from the link below:
   * **Windows Static Binaries:** [*http://ffmpeg.zeranoe.com/builds/*](http://ffmpeg.zeranoe.com/builds/)

* Then, you can easily provide the custom path to the folder containing ffmpeg executables or path of `ffmpeg.exe` executable(`for e.g ffmpeg/bin`) itself to the [**`custom_ffmpeg`**](https://github.com/abhiTronix/vidgear/wiki/WriteGear#parameters-and-attributes-wrench) parameter of WriteGear API. 

&nbsp;

## MacOS FFmpeg Installation
**The WriteGear API supports ffmpeg's Manual Configuration and Auto-Detection methods on a MacOS machine.**

### A. Auto-Detection: (_Recommended Approach_)
  * If WriteGear API fils to receives any input from user on parameter [**`custom_ffmpeg`**](https://github.com/abhiTronix/vidgear/wiki/WriteGear#parameters-and-attributes-wrench), then on MacOS system, it tries to auto-detects the required FFmpeg installed binaries through validation test that employs `subprocess` python module.

**Tip::bulb: You can learn about installing FFmpeg on your MacOS machine from [here](https://trac.ffmpeg.org/wiki/CompilationGuide/macOS)**

### B. Manual Configuration:

* You can also manually download the latest MacOS Static Binaries(*only x64 Binaries*) from the link below:
  * **MacOS Static Binaries:** [*http://johnvansickle.com/ffmpeg/*](http://johnvansickle.com/ffmpeg/)

* Then, you can easily provide the custom path to the folder containing ffmpeg executables or path of `ffmpeg` executable(`for e.g ffmpeg/bin`) itself to the [**`custom_ffmpeg`**](https://github.com/abhiTronix/vidgear/wiki/WriteGear#parameters-and-attributes-wrench) parameter of WriteGear API. 

   
