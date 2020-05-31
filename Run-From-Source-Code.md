This page documents how to run Video2X from source code.

### Prerequisites

- **GPU driver**
The appropriate driver for your GPU (not SDK)
- **Python 3.8**
Download: https://www.python.org/downloads/windows/
- **FFmpeg Windows Build**
Download: https://ffmpeg.org/download.html
- **One of the supported drivers**
  - **waifu2x-caffe** (designed for Nvidia CUDA/cuDNN)
  Download: https://github.com/lltcggie/waifu2x-caffe  releases
  - **waifu2x-converter-cpp**
  Download: https://github.com/DeadSix27  waifu2x-converter-cpp/releases
  - **waifu2x-ncnn-vulkan**
  Download: https://github.com/nihui/waifu2x-ncnn-vulkan  releases
  - **Anime4KCPP**
  Download: https://github.com/TianZerL/Anime4KCPP  releases
  - **srmd-ncnn-vulkan**
  Download: https://github.com/nihui/srmd-ncnn-vulkan  releases

### Installing Dependencies

First, clone the video2x repository.

```shell
git clone https://github.com/k4yt3x/video2x.git
cd video2x/src
```

#### Windows

You may run the `video2x_setup.py` script to install and configure the dependencies automatically. This script is designed and tested on Windows 10.

This script will install the newest version of `ffmpeg`, and all upscaling drivers to `%LOCALAPPDATA%\\video2x` and all required python libraries.

```shell
python video2x_setup.py
```

Alternatively, you can also install the dependencies manually. Please refer to the prerequisites section to see what's needed.

You will also need to install python dependencies before start using video2x. Install simply by executing the following command.

```shell
pip install -r requirements-windows.txt
```

#### Linux

1. Install Python and FFmpeg.
1. Install required Python libraries.

    ```shell
    pip install -r requirements-linux.txt
    ```

1. Install driver of your choice. This can be done in any preferred or feasible way.
1. Update the configuration file and replace the driver's path with the path of the driver you've just installed.

## Running Video2X

After all dependencies have been installed, use the following commands to run Video2X.

```shell
python video2x.py # launch Video2X CLI
python video2x_gui.py # launch Video2X GUI
```
