__Problem:__ Write a C++ program that uses ffmpeg to generate a video that includes one or more images and rectangles that moves across the screen.

To solve this problem, read [[ffmpeg]] and study the [gen_video_1](https://github.com/csusbdt/202-2017-fall/tree/master/gen_video_1) example code.  Use ffmpeg to read in a single image and convert to raw pixel data.

To solve this problem, I used the following from the C++ standard library.

* popen
* fopen

Use an object-oriented design.  Develop an Image class that can be used to load image data from the file system and render into video frames.  Also develop a Rectangle class similar to the previous assignment.
Define an Object class from which the Image and Rectangle classes inherit.
Define a draw function in the object class and in your simulation loop 
call the draw function of the objects so they can draw themselves into the frame.

__Requirements:__

* The code satisfies the course readability criteria. (See [[Syllabus]].)
* The resulting program generates a video of an image moving across screen.
* The code follows an object-oriented design.
* The code relies on an Image class to load and render the moving image.
* The code uses the Rectangle class to render one or more rectangles.
* The code defines an Object class that is the parent class of both the Image and Rectangle classes.
* Project files are in a GitHub repository.
* The repository contains no derived files such as _a.out_ or
other unnecessary files such as _.DS_Store_.
