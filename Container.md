This page covers the usage of Video2X's container image.

## Prerequisites

- Docker, Podman, or another OCI-compatible runtime
- A GPU that supports the Vulkan API
  - Check the [Vulkan Hardware Database](https://vulkan.gpuinfo.org/) to see if your GPU supports Vulkan

## Upscaling a Video

You can use the following command to upscale a video to 720p with waifu2x.

```shell
docker run -it --rm --gpus all -v /dev/dri:/dev/dri -v $PWD:/host ghcr.io/k4yt3x/video2x:5.0.0-beta4-cuda -i input.mp4 -o output.mp4 -p3 upscale -h 720 -a waifu2x -n3
```

Here's a more detailed explanation of the arguments:

```shell
docker run -it --rm \                          # remove the container when done
    --gpus all -v /dev/dri:/dev/dri \          # enable and mount the GPU
    -v $PWD:/host \                            # bind the current directory as the container's /host
    ghcr.io/k4yt3x/video2x:$TAG \              # the container image's URL and tag (e.g., 5.0.0-cuda)
    -i input.mp4 -o output.mp4 \               # input and output file path
    -p3 \                                      # launch 3 processes
    upscale \                                  # set mode to upscale (the other is interpolate)
    -h 720 \                                   # set output height to 720px (aspect ratio is preserved)
    -a waifu2x \                               # use waifu2x to upscale
    -n3                                        # set noise level to 3
```

More detailed information will be added later.
