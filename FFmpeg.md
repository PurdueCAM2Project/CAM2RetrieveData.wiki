## What is FFmpeg?

FFmpeg is the leading multimedia framework, able to decode, encode, transcode, mux, demux, stream, filter and play pretty much anything that humans and machines have created. It supports the most obscure ancient formats up to the cutting edge. No matter if they were designed by some standards committee, the community or a corporation. It is also highly portable: FFmpeg compiles, runs, and passes our testing infrastructure FATE across Linux, Mac OS X, Microsoft Windows, the BSDs, Solaris, etc. under a wide variety of build environments, machine architectures, and configurations.

## Why do we need this?

Specifically for CAM2 database team, we want to prepare enough image data for the image processing team. Since most of the network cameras are video steams, of course we can manually do a screenshot every second to get the image but this is clearly not an efficient way. Life becomes much easier with FFmpeg, you can simply use one command to extract thousands of frames from a given video in a short time. It can also handle multiple video inputs at the same time.

## How to install?

For Linux user: ```sudo apt install ffmpeg```

For Max user: ```brew install ffmpeg```

For Windows user: install linux and then do ```sudo apt install ffmpeg```

## Some useful commands:

