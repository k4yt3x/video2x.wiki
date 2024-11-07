> [!IMPORTANT]
> The information on this page is outdated.

This page covers the basics of using Video2X's command line interface.

The easiest way to run Video2X is to use the full build. Download the latest GUI release from [here](https://github.com/k4yt3x/video2x/releases/tag/4.8.1). Extract the full release ZIP file and you'll get these files:

![Video2X Release Files](https://user-images.githubusercontent.com/21986859/81489846-28633380-926a-11ea-9e81-fb92f492e14c.png)

Simply double click on `video2x_gui.exe` to launch the GUI.

![Video2X GUI Main Tab](https://user-images.githubusercontent.com/21986859/81489858-4c267980-926a-11ea-9ab2-38ec738f2fb6.png)

Then, drag the videos you wish to upscale into the window and select the appropriate output path.

![drag-drop](https://user-images.githubusercontent.com/21986859/81489880-7bd58180-926a-11ea-85ae-b72d2f4f5e72.png)

Tweak the settings if you want to, then hit the start button at the bottom and the upscale will start. Now you'll just have to wait for it to complete. Not that the progress bar might freeze at the beginning of processing and after it reaches 100%. FFmpeg will need some time to decode/encode the frames, and there's no way for Video2X to know & display those two steps' progress.

![upscale-started](https://user-images.githubusercontent.com/21986859/81489924-ce16a280-926a-11ea-831c-6c66b950f957.png)
