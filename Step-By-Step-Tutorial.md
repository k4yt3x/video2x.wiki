## Step-By-Step Tutorial (Nvidia/CUDA)

### Last edit:
- Date: `March 11, 2019`
- `Video2X` version: `2.6.0`
- `FFMPEG` version: `4.1`
- `waifu2x-caffe` version: `1.2.0.2`

### Python Environment

`Video2X` relies on Python 3 to run. If you don't have Python installed already, you'll need to get it from [Python Releases for Windows](https://www.python.org/downloads/windows/). Once there, go ahead and download the latest Python 3 release for Windows as shown below.

![image](https://user-images.githubusercontent.com/21986859/54154140-95392e80-4417-11e9-9bf4-c9df8af205c0.png)

![image](https://user-images.githubusercontent.com/21986859/54154212-bf8aec00-4417-11e9-85e9-fc0e7721fbbb.png)

After downloading the Python installer, run it and follow the instructions to install Python. **It's highly recommended to check the box for "Add Python X.X to PATH"**, as it makes using Python in command line much easier. The rest of the tutorial will assume that you have this box checked during installation. [[1]]

![image](https://user-images.githubusercontent.com/21986859/54154736-fc0b1780-4418-11e9-99f8-834bbc15a86f.png)

### Downloading Video2X to Your Computer

There are several ways to download `Video2X` to your computer. For people who know how to use `git` and has git installed on their computer, you can use `git` to clone the `Video2X` repository:

```bash
$ git clone https://github.com/K4YT3X/video2x.git
```

For those who don't have `git` and only wants to use the program, you can download the zip file of the repository by clicking the following button on the website of the `Video2X` repository:

![image](https://user-images.githubusercontent.com/21986859/54155008-94a19780-4419-11e9-8214-797783bf4a92.png)

If you chose to download the zip file, extract it to anywhere you would like on the system, and it should look something like this:

![image](https://user-images.githubusercontent.com/21986859/54155113-d9c5c980-4419-11e9-8a35-eac72275da63.png)

### Setting Video2X Up

Before running `Video2X`, we need to install all its dependencies first. Open up a command line window and enter the folder that contains the `Video2X` Python files. Here's how you should do it:

1. Open a command line window by pressing `Windows+R`, type `cmd` in the window popped up and click "OK".
2. In file explorer, navigate to the `bin` folder within the `Video2X` folder, and click on the address bar of file explorer and copy everything using `Ctrl+C`.
3. Type `cd[space]` in the command line window, press `Ctrl+V` to paste the path we just copied and hit `Enter`.
4. You can optionally run the `dir` command to check if you're in the right folder (You are if the files shown in the terminal matches what's in the folder in your file explorer).

![image](https://user-images.githubusercontent.com/21986859/54155701-1a721280-441b-11e9-94b1-0b97e2809297.png)

Now that you are in the folder containing the `Video2X` Python files, we need to install all dependencies by executing the `video2x_setup.py` script:

``` bash
$ python video2x_setup.py
```

If the script is taking a long time, don't worry. It has to download `FFMPEG` and `waifu2x-caffe` and put them in place. All files will be downloaded into `%LOCALAPPDATA%\video2x`.

![image](https://user-images.githubusercontent.com/21986859/54156267-4cd03f80-441c-11e9-8fe8-d0370e487626.png)

The exclamation marks on screen simply shows you that the download is still going. The number of exclamation marks should keep growing as the download goes on.

![image](https://user-images.githubusercontent.com/21986859/54156299-5f4a7900-441c-11e9-8425-598d769ad3dd.png)

If everything finishes successfully, you should see the script saying "Script finished successfully". Now you're ready to move on to running `Video2X` for the first time.

![image](https://user-images.githubusercontent.com/21986859/54156646-0f1fe680-441d-11e9-8a8f-9cb1fc4be4d0.png)

### Command Line Paths Short Introduction

If you're unfamiliar with folders (directories) in command lines, then here's a short section that might help you to get started.

For example, if you downloaded the sample input video to `C:\Users\[YourUsername]\Downloads`, then the full path of your input video will be `C:\Users\[YourUsername]\Downloads\sample_input.mp4`, vice versa. The output path is also relative. If you want to export the output video to the current directory, just specify the output video name such as `output.mp4`. However, if you want to put the output video in a different directory, you should use relative or absolute path, such as `C:\Users\[YourUsername]\Desktop\output.mp4`.

### Running Video2X for the First Time

Before running the script, make sure that you're in the `bin` folder of `Video2X` as mentioned above in the ["Setting Video2X Up"](#setting-video2x-up) section.

To run the script, you'll first need to construct a command. You can follow the following recipe to create create a command easily.

1. Type `python video2x.py -m gpu` in the command line.
1. Determine how big you want the output video to be. For example, if you want the video to be 2 times bigger than the original, append `-r 2` to the end of the command. Now the command should look something like `python video2x.py -m gpu -r 2`.
1. You can also specify the output video size by directly specifying the width and height. To do this, append `--width=[output video width]` and `--height=[output video height]` to the end of the command. The command should then look something like this if the output video will have a size of 1920x1080: `python video2x.py -m gpu -r 2 --width=1920 --height=1080`.
1. Then, append `-i` to the command, type `Space`, and simply drag the video you want to enlarge into the command line window like this:
![image](https://user-images.githubusercontent.com/21986859/54157200-362ae800-441e-11e9-9d2a-08383fb9c38b.png)
1. Finally, append `-o` to the command, type `Space`, and type in a path of where you want the output video to be stored, or simply drag the original video into the command line window again and change the name a little like such:
![image](https://user-images.githubusercontent.com/21986859/54157387-9588f800-441e-11e9-8b32-408b65e65461.png)

With the command constructed, we can now execute `Video2X` and let it do its magic. Depending on your system and hardware setup, it might ask you some questions like:

![image](https://user-images.githubusercontent.com/21986859/54157442-b81b1100-441e-11e9-9047-d6638690e926.png)

In such cases, it's recommended to just press `Enter` and `Video2X` will choose an optimum value for whatever that's not quite appropriate for your system environment. Alternatively, you can also specify the `-b` or `--batch` option in the command, which will automatically select all the default values for you.

![image](https://user-images.githubusercontent.com/21986859/54157641-1e079880-441f-11e9-8056-2c3028f88312.png)

After that, you can just sit back and wait for the magic spell to finish. Depending on the length, the desired size of your video and your hardware's capability, **it might take a really long time (hours even days) to complete**. You'll be able to see a progress bar located at the bottom of your screen as it's running, which tells you the progress and the estimate time of finishing. If you want to abort the script at any time, press `Ctrl+C`. [[2]]

![image](https://user-images.githubusercontent.com/21986859/54158055-0e3c8400-4420-11e9-92d5-a6c0b57db8df.png)

When the script finishes, you'll find the output video at your specified location. Have fun with your video! If you have any questions or suggestions, feel free to [open a new issue](https://github.com/K4YT3X/video2x/issues/new).

![image](https://user-images.githubusercontent.com/21986859/54158782-b4d55480-4421-11e9-9bb7-7a6e4d22edb4.png)

### Footnotes

[[1]]: To explain why this needs to be checked, if you don't add Python binary location into to PATH, you'll have to type the full path to the Python interpreter like: `C:\Users\K4YT3X\AppData\Local\Programs\Python\Python37\python.exe`. However, if you add the Python interpreter path into the PATH environment variable, you'll only have to execute `python`.

[[2]]: The program will attempt to shutdown gracefully, and if it gets stuck, you can also try closing the window directly. Closing the window will force the script to terminate, but it might fail to delete some temporary files, despite the fact that they should be deleted successfully most of the time. You can delete the files manually. They're located at `%TEMP%\video2x` (just type this into file explorer and hit `Enter`).

[1]: https://github.com/K4YT3X/video2x/wiki/Step-By-Step-Tutorial#footnotes
[2]: https://github.com/K4YT3X/video2x/wiki/Step-By-Step-Tutorial#footnotes