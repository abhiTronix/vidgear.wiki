# Windows FFmpeg Installation

  VidGear's `WriteGear` Class supports both **FFmpeg Manual Configuration and Auto-Installation on Windows**. 
  ## A. Manual Configuration:
  To manually download and extract the latest Windows Static Binaries(*Based on Windows BitMode*) from below:

  **Windows version:** [http://ffmpeg.zeranoe.com/builds/](http://ffmpeg.zeranoe.com/builds/)
 
  Then, You can provide the path to the folder (`For e.g FFmpeg/bin`) containing `ffmpeg.exe` or path of `ffmpeg.exe` directly to the [`custom_ffmpeg`](https://github.com/abhiTronix/vidgear/wiki/WriteGear-Class#parameters-and-attributes-wrench) parameter of WriteGear Class. 

---

  ***Warning: :warning: If binaries were not found at the manually specified path, `WriteGear` class will disable the Compression Mode!***

---


  ## B. Auto-Installation: 
  If `WriteGear` class receives no input from the user on parameter `custom_ffmpeg`, then on Windows OS, it auto-installs the required FFmpeg Static Binaries according to your system requirements into the Temp directory (i.e. `C:\TEMP`).

---

  #### Important Notes: :warning:

  * **The files downloaded to Temp directory (i.e. `C:\TEMP`), may get deleted if you machine shutsdown or restarts.**

  * **You can also provide a manual path to override save path for auto-installation FFmpeg Static Binaries through [`-ffmpeg_download_path`](https://github.com/abhiTronix/vidgear/wiki/Compression-Mode:-FFmpeg#2-supported-encoders-and-parameters) output parameter.**

  * **If binaries were found at the specified path, `WriteGear` skips the auto-installation step.**

  * ***If binaries fail to download or extract, `WriteGear` class will disable the Compression Mode!***

---

    Linux version: http://johnvansickle.com/ffmpeg/
   
