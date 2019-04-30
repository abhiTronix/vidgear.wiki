# Windows FFmpeg Installation

  VidGear's `WriteGear` Class suports both  Manual Configuration and Auto FFmpeg Installation on Windows. 
  ## Manual Configuration:
  To manually download and extract the latest Windows Static Binaries(Based on Windows BitMode) from here:

  **Windows version:** [http://ffmpeg.zeranoe.com/builds/](http://ffmpeg.zeranoe.com/builds/)
 
  Then, You can provide the path to folder `i.e FFmpeg/bin` containing `ffmpeg.exe` or path of `ffmpeg.exe` directly to the [`custom_ffmpeg`](https://github.com/abhiTronix/vidgear/wiki/WriteGear-Class#parameters-and-attributes-wrench) parameter of WriteGear Class. 

  ## Auto-Installation: 
  If `WriteGear` Class receives no input from the user on parameter `custom_ffmpeg`, then on Windows OS, it auto-installs the required FFmpeg Static Binaries according to your system requirements into the Temp directory (i.e. `C:\TEMP`). If binaries where found at the specified place, `WriteGear` skips the auto-installation step.

  ***Note: :warning: You can also provide manual path to save auto-installation FFmpeg Static Binaries through [`-ffmpeg_download_path`](https://github.com/abhiTronix/vidgear/wiki/Compression-Mode:-FFmpeg#2-supported-encoders-and-parameters) output parameter.***

    Linux version: http://johnvansickle.com/ffmpeg/
   
