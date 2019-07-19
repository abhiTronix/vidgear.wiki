<h1 align="center">
  <img src="https://abhitronix.github.io/img/vidgear/vidgear logo.svg" alt="VidGear Logo" width="50%"/>
</h1>

# Installing FFmpeg binaries for VidGear:

   ---

   **Warning: :warning:** *If binaries were not found at the manually specified path, `WriteGear` class will disable the Compression Mode!*

   ---

&nbsp;

## Linux FFmpeg Installation
   VidGear's [**`WriteGear`**](https://github.com/abhiTronix/vidgear/wiki/WriteGear) supports both **FFmpeg Manual Configuration and Auto-Detection on Linux machine**.

   ### A. Manual Configuration:

   * To manually download the latest Linux Static Binaries(*Based on BitMode(x86/x64)*) from below:

      * **Linux Static Binaries:** [*http://johnvansickle.com/ffmpeg/*](http://johnvansickle.com/ffmpeg/)
 
   * Then, You can provide the path to the folder (`For e.g FFmpeg/bin`) containing `ffmpeg` or path of `ffmpeg` executables directly to the [**`custom_ffmpeg`**](https://github.com/abhiTronix/vidgear/wiki/WriteGear#parameters-and-attributes-wrench) parameter of WriteGear Class. 


### B. Auto-Detection: (Recommended)
  * If `WriteGear` API receives no input from the user on parameter [**`custom_ffmpeg`**](https://github.com/abhiTronix/vidgear/wiki/WriteGear#parameters-and-attributes-wrench), then on Linux OS, it auto-detects the required FFmpeg installation through validation test that search for `ffmpeg` using subprocess python module.

  * **You can install easily install official FFmpeg according to your Linux Distro by following [this latest Blog post](https://www.tecmint.com/install-ffmpeg-in-linux/)**


&nbsp; 

## Windows FFmpeg Installation

  VidGear's [**`WriteGear`**](https://github.com/abhiTronix/vidgear/wiki/WriteGear) Class supports both **FFmpeg Manual Configuration and Auto-Installation on Windows only**.
 
  ### A. Manual Configuration:
      
 * To manually downloadthe latest Windows Static Binaries(*Based on BitMode(x86/x64)*) from below:

    * **Windows Static Binaries:** [*http://ffmpeg.zeranoe.com/builds/*](http://ffmpeg.zeranoe.com/builds/)
 
 * Then, You can provide the path to the folder (`For e.g FFmpeg/bin`) containing `ffmpeg.exe` or path of `ffmpeg.exe` directly to the [**`custom_ffmpeg`**](https://github.com/abhiTronix/vidgear/wiki/WriteGear#parameters-and-attributes-wrench) parameter of WriteGear Class. 

     ---

     ***Warning: :warning: If binaries were not found at the manually specified path, `WriteGear` class will disable the Compression Mode!***

     ---


  ### B. Auto-Installation: (Recommended)
  * If `WriteGear` receives no input from the user on parameter [**`custom_ffmpeg`**](https://github.com/abhiTronix/vidgear/wiki/WriteGear#parameters-and-attributes-wrench), then on Windows OS, it auto-installs the required FFmpeg Static Binaries according to your system requirements into the Temp directory (i.e. `C:\TEMP`).

    ---

    #### Important Notes: :warning:

    * **The files downloaded to Temp directory (i.e. `C:\TEMP`), may get deleted if your machine shutsdown or restarts.**

    * ***You can also provide a manual path to override save path for auto-installation FFmpeg Static Binaries through [`-ffmpeg_download_path`](https://github.com/abhiTronix/vidgear/wiki/Compression-Mode:-FFmpeg#2-supported-encoders-and-parameters) output parameter.***

    * **If binaries were found at the specified path, `WriteGear` skips the auto-installation step.**

    * ***If binaries fail to download or extract, `WriteGear` class will disable the Compression Mode!***

    ---
   
