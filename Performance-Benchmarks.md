Below you can see how good different system configurations perform while performing the same upscaling test on the same video. Counted will be the end-performance in the GUI/CLI, not the FPS during the upscaling since this doesn't reflect real life performance.

Video: https://www.youtube.com/watch?v=MT-70ni4Ddo (720p / H264)

| Video2x Version | Driver | Scale Ratio | CPU | GPU | SSD / HDD | Total time | FPS |
| --------------- | -------- | ---- | -------- | ------ | ----- | ----- | ---- |
| 2.3.1           | SRMD NCNN Vulkan | 4.00 | Ryzen 7 3700X     | RTX 2060 Super      | SSD | 561.4801s | 1.50 |


Video: [Sample Video (240P) 4.54MB](https://files.k4yt3x.com/Resources/Videos/sample_input.mp4)
Original clip size: 426x240 pixels, 19.019 seconds (456 frames)

| Video2x Version | Driver | Input Resolution | Output Resolution | Scale Ratio | CPU | GPU | SSD / HDD | Total time | FPS |
| --------------- | -------- | ----- | ----- | ---- | -------- | ------ | ----- | ----- | ---- |
| 2.4.0           | Waifu2X Caffe - GPU | 426x240 | 852x480 | 2.0 | i9-9900k | RTX 2080ti | SSD - 970 evo | 59.12s | 9.4 it/s |
| --------------- | -------- | ----- | ----- | ---- | -------- | ------ | ----- | ----- | ---- |
| 2.4.0           | Waifu2X Caffe - GPU | 426x240 | 1704x960 |  4.0 | i9-9900k | RTX 2080ti | SSD - 970 evo | 213.63s | 2.2 it/s |
| --------------- | -------- | ----- | ----- | ---- | -------- | ------ | ----- | ----- | ---- |
| 2.4.0           | Waifu2X Caffe - GPU | 426x240 | 3834x2160 | 9.0 | i9-9900k | RTX 2080ti | SSD - 970 evo | ~2800s | 6 s/it |