This page covers the usage of Video2X's container image.

## Prerequisites

- Docker, Podman, or another OCI-compatible runtime
- A GPU that supports the Vulkan API
  - Check the [Vulkan Hardware Database](https://vulkan.gpuinfo.org/) to see if your GPU supports Vulkan

## Upscaling a Video

This section documents how to upscale a video to 720p with waifu2x. Replace `$TAG` with the latest tag, which can be found [here](https://github.com/k4yt3x/video2x/pkgs/container/video2x) (e.g., 5.0.0).

### AMD GPUs

Make sure your host has the proper GPU and Vulkan libraries and drivers, then use the following command to launch the container:

```shell
docker run -it --rm --device=/dev/dri -v $PWD:/host ghcr.io/k4yt3x/video2x:$TAG -i input.mp4 -o output.mp4 -p3 upscale -h 720 -a waifu2x -n3
```

### NVIDIA GPUs

In addition to installing the proper drivers on your host, `nvidia-docker2` (NVIDIA Container Toolkit) must also be installed on the host to use NVIDIA GPUs in containers. Below are how to install it for some of the popular Linux distributions:

- Debian/Ubuntu
  - Follow the [official guide](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html#setting-up-nvidia-container-toolkit) to install `nvidia-docker2`
- Arch/Manjaro
  - Install `nvidia-docker` from the AUR
  - `yay -S nvidia-docker`

Once all the prerequisites are installed, you can launch the container:

```shell
docker run -it --rm -v $PWD:/host ghcr.io/k4yt3x/video2x:$TAG -i input.mp4 -o output.mp4 -p3 upscale -h 720 -a waifu2x -n3
```

### Command Breakdown

```shell
docker run -it --rm \               # remove the container when done
    --device=/dev/dri \             # mount and enable the GPU (AMD only)
    -v $PWD:/host \                 # bind the current directory as the container's /host
    ghcr.io/k4yt3x/video2x:$TAG \   # the container image's URL and tag (e.g., 5.0.0-cuda)
    -i input.mp4 -o output.mp4 \    # input and output file path
    -p3 \                           # launch 3 processes
    upscale \                       # set mode to upscale (the other is interpolate)
    -h 720 \                        # set output height to 720px (aspect ratio is preserved)
    -a waifu2x \                    # use waifu2x to upscale
    -n3                             # set noise level to 3
```

More detailed information will be added later.
