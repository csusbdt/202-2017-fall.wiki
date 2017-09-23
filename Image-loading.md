__Problem:__ Write a C++ program that uses ffmpeg to generate a video that includes an image that moves across the screen.

To solve this problem, read [[ffmpeg]] and study the [gen_video_1](https://github.com/csusbdt/202-2017-fall/tree/master/gen_video_1) example code.  Use ffmpeg to read in a single image and convert to raw pixel data.

To solve this problem, I used the following from the C++ standard library.

* popen
* fopen

Use an object-oriented design.  Develop an Image class that can be used to load image data from the file system and render into video frames.

__Requirements:__

* resulting program generates a video with an image moving across screen
* code should follow an object-oriented design
* code relies on an Image class to load and render the moving image
