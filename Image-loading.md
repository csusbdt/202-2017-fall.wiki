__Problem:__ Write a C++ program that uses ffmpeg to generate a video that includes 2 or more images moving across the screen.

To solve this problem, use ffmpeg to read in image files and convert them to raw pixel data.
The following sample command shows how to run ffmpeg to read an image file named _input.png_
and write the raw pixel data into its standard output stream.

~~~
ffmpeg -i input.png -f rawvideo -pix_fmt rgb24 -
~~~

Use an object-oriented design.  Develop an Image class that loads image data from the file system and renders into video frames.  

__Requirements:__

* The code satisfies the course readability criteria. (See [[Syllabus]].)
* The resulting program generates a video of 2 or more images moving across the screen.
* The code follows an object-oriented design.
* The code relies on an Image class to load and render the images.
* Project files are in a GitHub repository.
* The repository contains no derived files such as _a.out_ or
other unnecessary files such as _.DS_Store_.
