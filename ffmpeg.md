## Overview

This assignment relies on the use of ffmpeg to solve several problems given below.

## Background

Ffmpeg is a free and open source program that enables manipulation of video and audio data.
See the [ffmpeg documentation](https://ffmpeg.org/ffmpeg.html).

The following command illustrates one way to convert a wav file to an mp3 file.

    ffmpeg -i song.wav song.mp3

As another example, the following resizes a video from 1024x768 (the size of big.mp4) to 256x192
(the resulting size of small.mp4).

    ffmpeg -i big.mp4  -frame_size 256x192 small.mp4

## Processing steps

The general processing steps carried out by ffmpeg are illustrated as follows.

~~~
input file ---> encoded data ---> raw data ---> raw data ---> encoded data ---> output file
            |                 |             |             |                 |
         demuxer           decoder        filter       encoder            muxer
~~~

The video and audio data within the input file are separated by a _demuxer_ into separate audio and video streams.
These streams are still encoded, which means they are compressed or otherwise not in a raw video frame format.

A _decoder_ decodes the encoded audio and video data into raw data format.
With audio data, you get a stream of audio samples. 
With video data, you get a stream of raw video frames, which is a sequence of pixel color values.

A _filter_ manipulates the raw data streams in some way.
For example, the filter could embed text in the video or reverse the color values or apply some other type of manipulation.

An _encoder_ encodes the raw audio and video streams into a compressed format to reduce space consumption.

Then, ffmpeg writes the result into an _output file_, which should be a playable audio or video file.

The general command line syntax for running ffmpeg is as follows.

~~~
ffmpeg [global options]                        \
       [input file 0 options] -i input_file_0  \
       [input file 1 options] -i input_file_1  \
       ... other input files                   \
       [output file options] output_file       \
       ... other output files                  \
~~~

You can get some information from ffmpeg using the help system built into it.
The following shows how to make ffmpeg display information about the different
filters, muxers, demuxers, decoders, and encoders to which it has access.

~~~
ffmpeg -filters         # display list of available filters
ffmpeg -h filter=fade   # display information about the filter named 'fade'

ffmpeg -formats         # display list of file formats
ffmpeg -h muxer=wav     # display information about the muxer named 'wav'
ffmpeg -h demuxer=wav   # display information about the demuxer named 'wav'

ffmpeg -codecs          # display list of available codecs
ffmpeg -decoders        # display list of available decoders
ffmpeg -encoders        # display list of available encoders
ffmpeg -h decoder=h264  # display information about the decoder named 'h264'
ffmpeg -h encoder=h264  # display information about the encoder named 'h264'
~~~

__map option__

Although we will not use the map option is this course, 
I want to make a brief note of it here
in case it's useful to someone at some point.
The following is an example of the map option.

~~~
ffmpeg -i input.mov -i input.wav -map 0:v -map 1:a output.mov
~~~

In the above command, the first input file _input.mov_ becomes input _0_
and the second input file _input.wav_ becomes input _1_.
These numbers are used by the map option as follows.

In the example command, `-map 0:v` means select the video stream from input _0_
and `-map 1:a` means select the audio stream from input _1_.
These selected streams are merged into the resulting video file _output.mp4_.

The following example extracts the audio stream from _beethovan.mp4_
and the video stream from _mandlebrot.mp4_ and then merges them into _output.mp4_.

~~~
ffmpeg -i beethovan.mp4 -i mandlebrot.mp4 -map 0:a -map 1:v output.mp4
~~~

__controlling duration__

It is sometime useful to control the duration of the output.
This can be done using `-t seconds` to specify the duration.
This is considered a global option and so can be placed anywhere in the command line.

## ffmpeg in this course

In this course we will experiment with the generation of video.
We will create a sequence of raw video frames and feed them to an instance of ffmpeg,
which will compress them using the MPEG4 encoding and output a playable video file named _output.mp4_.
Here is the command that we will use for this purpose:

~~~
ffmpeg -y -hide_banner                                       \
       -f rawvideo -pix_fmt rgb24 -s:v 720x480 -r 30 -i -    \
       -pix_fmt yuv420p -vcodec mpeg4 -an -q:v 5 output.mp4
~~~

The above three lines are actually interpreted as a single line by the command line processor
because a slash at the end of a line means the command continues onto the next line.

`-y` tells ffmpeg to overwrite output files without asking.

`-hide_banner` suppresses the display of build settings.

The order of command line options are important to ffmpeg.
`-y and -hide_banner` are global options that can be placed first.
Non-global options apply to specific streams of data and are placed before the stream is identified.

Normally, `-i` is used to specify the name of an input file to read from
but in our case we want ffmpeg to get the input data from its standard input stream.
We can do this by using a dash `-` instead of a filename.
So `-i -` tells ffmpeg to read input data through its standard input stream and
the options __preceding__ `-i -` describe the data.  These options are as follows.

`-f rawvideo` indicates the input data are raw video frames.

`-pix_fmt rgb24` indicates the input data are 24-bit RGB values.
So the value of each pixel in the video frame is specified with 3 bytes,
the first byte being the red value, the second the green value and the third the blue value.

`-s:v 720x480` specifies the dimensions of the video frame.

`-r 30` specifies the rate in frames per second.

The above options are needed to describe to ffmpeg the data coming in to its standard input stream.
The options __following__ `-i -` and preceding the output file name `output.mp4` 
tell ffmpeg how we want the output data structured. These options are as follows.

`-pix_fmt yuv420p ` tells ffmpeg to use the _yuv420p_ color space.

`-vcodec mpeg4` tells ffmpeg to compress the output video data using MPEG 4.

`-an` tells ffmpeg not to create an audio channel in the MPEG 4 file.

Mpeg 4 is a lossy compression algorithm.  We need to tell ffmpeg how much loss to tolerate,
which we do through a quality level. `-q:v 5` sets the quality level to 5.  Possible quality levels are 1 to 32.

The `ouput.mp4` at the end of the command specifies the name to use for the file that ffmpeg writes the mpeg 4
data into.  If output.mp4 doesn't exist, it is created.  If it does exist, then it is overwritten with new values.

See [gen_video_1](https://github.com/csusbdt/202-2017-fall/tree/master/gen_video_1)
for the use of the above command in a C++ program that generates a video with a simple animation.
The following are possible experiments that can be developed from gen_video_1.

* Use ffmpeg to read in an image and add it to the video.
* Develop an Image class that can be used to load and store image data from the file system.

Not sure about the following:

__Develop a means to render text in the video.__

See this [command line article](http://www.instructables.com/id/Add-text-to-images-with-Linux-convert-command/)
for possible help with the assignment or directly access the [documentation on convert](https://www.lifewire.com/convert-linux-command-unix-command-4097060).

Can also be done using bitmap fonts.
