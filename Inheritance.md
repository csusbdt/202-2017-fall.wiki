__Problem:__ Use inheritance in a C++ program that uses ffmpeg to generate a video that includes one or more images and rectangles that move across the screen.

Define an Object class with update and draw functions from which the Rectangle and Image classes inherit.
Populate a collection of objects with rectangles and images in an initialization phase.
Call the update and draw functions of objects in the simulation loop.
See [sdl_3](https://github.com/csusbdt/202-2017-fall/tree/master/sdl_3) for sample code that shows how
to so this.

__Requirements:__

* The code satisfies the course readability criteria. (See [[Syllabus]].)
* The resulting program generates a video that include multiple rectangles and images moving across screen.
* The code defines and uses an Object class that is the parent class of both the Image and Rectangle classes.
* Project files are in a GitHub repository.
* The repository contains no derived files such as _a.out_ or other unnecessary files such as _.DS_Store_.
