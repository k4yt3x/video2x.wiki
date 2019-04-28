This page will cover the basics of the Video2 configuration file.

## Paths in JSON

`\` is recognized in JSON as an escape character. Therefore, in order to say `\`, you will have to use double backward slashes like `\\`. Thus, all `\`s in paths in the configuration file has to be replaced with double slashes.

## Full Configuration

```javascript
{
  // waifu2x-caffe configuration
  "waifu2x_caffe": {

    // path of waifu2x-caffe-cui.exe
    "waifu2x_caffe_path": "C:\\Users\\K4YT3X\\AppData\\Local\\video2x\\waifu2x-caffe\\waifu2x-caffe-cui.exe",

    // the following arguments are straight out of waifu2x-caffee-cui.exe's help page
    // refer to waifu2x-caffe's user manual for more details
    "input_extention_list": null,
    "output_extention": null,
    "mode": "noise_scale",
    "scale_ratio": null,
    "scale_width": null,
    "scale_height": null,
    "noise_level": 3,
    "process": "gpu",
    "crop_size": 128,
    "output_quality": -1,
    "output_depth": 8,
    "batch_size": 1,
    "gpu": 0,
    "tta": 0,
    "input_path": null,
    "output_path": null,
    "model_dir": null,
    "crop_w": null,
    "crop_h": null
  },

  // waifu2x-converter-cpp configuratoin
  "waifu2x_converter": {

    // path that contains waifu2x-converter-cpp files
    // the path is a folder, not a single file
    "waifu2x_converter_path": "C:\\Users\\K4YT3X\\AppData\\Local\\video2x\\waifu2x-converter-cpp",

    // the following arguments are straight out of waifu2x-converter-cpp.exe's help page
    // refer to waifu2x-caffe's user manual for more details
    "output-format": null,
    "png-compression": null,
    "image-quality": null,
    "block-size": null,
    "disable-gpu": null,
    "force-OpenCL": null,
    "processor": null,
    "jobs": null,
    "model-dir": null,
    "scale-ratio": null,
    "noise-level": 3,
    "mode": "noise-scale",
    "silent": true,
    "output": null,
    "input": null
  },

  // FFmpeg configuration
  "ffmpeg": {
    "ffmpeg_path": "C:\\Users\\K4YT3X\\AppData\\Local\\video2x\\ffmpeg-latest-win64-static\\bin",

    // arguments to use when extracting frames from video(s)
    "video_to_frames": {

        // output frame quality
        // effective range for JPEG is from 2-31
        // where 2 being the best quality
        "-qscale:v": null,
        
        // hardware acceleration
        "-hwaccel": "auto",

        // overwrite existing files
        "-y": true
    },

    // arguments to use when converting frames back into video(s)
    "frames_to_video": {

        // quality of output video
        // effective range is from 0-63
        "-qscale:v": null,

        // quality of output audio
        "-qscale:a": null,

        // output frames format
        "-f": "image2",

        // output video codec, h264 by default
        "-vcodec": "libx264",

        // constant rate factor, defines quality of output H264 video
        // ranges from 0-51, 0 being lossless
        "-crf": 17,

        // output video bitrate
        "-b:v": null,

        // output pixel format
        "-pix_fmt": "yuv420p",

        // hardware acceleration
        "-hwaccel": "auto",

        // overwrite existing files
        "-y": true
    },

    // arguments to use when migrating tracks from old video(s) to new video(s)
    "migrating_tracks": {

        // track mapping
        // the default mapping migrates everything to the same track location of the new video
        "-map": "0:v:0?",
        "-map": "1?",

        // copy codec
        "-c": "copy",
        "-map": "-1:v?",

        // hardware acceleration
        "-hwaccel": "auto",

        // overwrite existing files
        "-y": true
    }
  },

  // Video2X general configuration
  "video2x": {

    // overwrite where Video2X stores its temporary files (e.g. extracted, upscaled frames, etc.)
    // by default, Video2X stores everything in %TEMP%\video2x
    "video2x_cache_folder": null,

    // format to use for extracted and upscaled frames
    "image_format": "png",

    // set this to true to tell Video2X not to delete the frames after the upscaling is done
    "preserve_frames": false
  }
}
```