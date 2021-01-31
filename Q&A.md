This page collects answers to some frequently-asked questions.

## Table of Contents <!-- omit in toc -->

- [No GPU Usage](#no-gpu-usage)
- [cudaSuccess (2 vs. 0) out of memory](#cudasuccess-2-vs-0-out-of-memory)
- [waifu2x-caffe-cui.exe returned non-zero exit status 1](#waifu2x-caffe-cuiexe-returned-non-zero-exit-status-1)

## No GPU Usage

**Q: There doesn't seem to be any GPU usage**

A: Go into the GPU page in task manager, and **switch one of the views to "Cuda"**. Now you should be able to see the GPU working hard. If Cuda doesn't seem to be working, it might be a bug. You may then choose to open an issue.

![image](https://user-images.githubusercontent.com/21986859/56875784-e5447280-6a10-11e9-93d6-b4ea8791ef78.png)

## cudaSuccess (2 vs. 0) out of memory

**Q: What's this error `Check failed: error == cudaSuccess (2 vs. 0) out of memory`?**

A: It's most likely that you're running too many threads. Try **reducing the amount the threads**.

![image](https://user-images.githubusercontent.com/21986859/56875941-e4601080-6a11-11e9-8bb3-84ac984f6945.png)

## waifu2x-caffe-cui.exe returned non-zero exit status 1

**Q: waifu2x-caffe failed and the error reads "blabla returned non-zero exit status 1". What's going on?**

A: waifu2x-caffe is based on CUDA and cuDNN. It will, therefore, only work on NVIDIA GPUs. If waifu2x-caffe fails without any progress being made, then try the following:

- Make sure that you have an NVIDIA GPU
- Update your GPU driver (regular GeForce driver will do)
- Make sure you have Microsoft Visual C++ Redistributables 2015 installed

If Video2X still fails, then feel free to open an new issue.

![image](https://user-images.githubusercontent.com/21986859/90739361-a0df8480-e29c-11ea-9b0f-3fa632f04cb6.png)
