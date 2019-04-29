This page collects answers to some frequently-asked questions.

## Table of Contents <!-- omit in toc -->

- [No GPU Usage](#no-gpu-usage)
- [cudaSuccess (2 vs. 0) out of memory](#cudasuccess-2-vs-0-out-of-memory)

## No GPU Usage

**Q: There doesn't seem to be any GPU usage**

A: Go into the GPU page in task manager, and **switch one of the views to "Cuda"**. Now you should be able to see the GPU working hard. If Cuda doesn't seem to be working, it might be a bug. You may then choose to open an issue.

![image](https://user-images.githubusercontent.com/21986859/56875784-e5447280-6a10-11e9-93d6-b4ea8791ef78.png)

## cudaSuccess (2 vs. 0) out of memory

**Q: What's this error `Check failed: error == cudaSuccess (2 vs. 0) out of memory`?**

A: It's most likely that you're running too many threads. Try **reducing the amount the threads**.

![image](https://user-images.githubusercontent.com/21986859/56875941-e4601080-6a11-11e9-8bb3-84ac984f6945.png)