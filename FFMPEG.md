# Using FFMPEG on Embox

This page describes how to use [FFMPEG](https://ffmpeg.org/) on Embox. FFMPEG is used as backend to process video for OpenCV.

## FFMPEG Test Project

FFMPEG test project is designed to verify the correct installation and functionality of FFMPEG within an Embox environment. 

### Scripts

The project comprises two primary scripts:

#### 1. `version.cpp`

**Location:** project/ffmpeg/cmds/version.cpp

This script is responsible for printing the version number of the installed FFMPEG library. 

#### 2. `ffmpeg_test.cpp`

**Location:** project/ffmpeg/cmds/ffmpeg_test.cpp

This script performs a more comprehensive test of FFMPEG's functionality. It checks if FFMPEG could open video file, find video stream in it, decode it and print frame sizes.

### Usage

To utilize this test project, follow these steps:

1. Compile this template (it requires a few minutes as it builds libstdc++ and ffmpeg from source)
```
 	make confload-platform/ffmpeg/arm-qemu
 	make
```

2. Run Embox through auto_qemu script
```
 	./scripts/qemu/auto_qemu
```

3. Run `ffmpeg_version` in Embox console
If everythings is all right you will see
```
root@embox:/#ffmpeg_version 
FFMPEG 4.3.1
```

Also run `ffmpeg_test` in Embox console to ensure videos are opened without any issues

**Note:** Ensure that the "test.mp4" video file is present in the appropriate directory.

This test project serves as a valuable tool for confirming the successful integration and functionality of FFMPEG, paving the way for its utilization in OpenCV-based video processing tasks within Embox.