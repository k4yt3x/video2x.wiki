This page covers the basics of using Video2X's command line interface.

## Basic Upscale Example

You can use the following command to upscale a video to 720p with waifu2x.

```shell
python -m video2x -i input.mp4 -o output.mp4 -p3 upscale -h 720 -a waifu2x -n3
```

Here's a more detailed explanation of the arguments:

```shell
python -m video2x \               # execute the video2x module
    -i input.mp4 -o output.mp4 \  # input and output file path
    -p3 \                         # launch 3 processes
    upscale \                     # set mode to upscale
    -h 720 \                      # set output height to 720px (aspect ratio is preserved)
    -a waifu2x \                  # use waifu2x to upscale
    -n3                           # set noise level to 3
```

If you would like to tweak any algorithm-specific settings, specify the corresponding arguments after `--`. To see a help page for algorithm-specific settings, use `-a` to select the algorithm and append `-- --help` as demonstrated below. This will print all algorithm-specific settings and descriptions.

```shell
python -m video2x -a waifu2x -- --help
```

## Basic Frame Interpolation Example

You can use the following command to 2x the frame rate of a video with RIFE.

```shell
python -m video2x -i input.mp4 -o output.mp4 -p3 interpolate -a rife
```

Here's a more detailed explanation of the arguments:

```shell
python -m video2x \               # execute the video2x module
    -i input.mp4 -o output.mp4 \  # input and output file path
    -p3 \                         # launch 3 processes
    interpolate \                 # set mode to interpolate
    -a rife                       # use RIFE to upscale
```
