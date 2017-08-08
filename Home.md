## Schedule of Course Topics

* pointers
* Linux command line
* classes and objects
* arrays
* input/output
* makefiles
* Doxygen
* sorting

## Problems

* [[Web page generation]]
* [[Linked list]] -- will demonstrate implementation of a binary search tree of int
* [[Video generation]]
* [[Image loading]] -- will demonstrate something similar with SDL
* [[Image class]] -- will demonstrate something similar with SDL
* [[Text class]] 
* Generate an animated video from your code.  You video should include loaded images and text.

## Overview

This course covers object-oriented design with C++.
Classes and their instances (objects) are the central
language elements that enable object-oriented design.
Many of the programs we write will use an object-oriented approach.

I will demonstrate the use of several software development tools, 
incremental development and object-oriented design 
by building a video generation library in several phases of development.
The system will make use of [[ffmpeg]].
My project will follow the same milestones that students are
required to meet for each increment of development.

Students will define their own development projects that
are implemented incrementally and follow an object-oriented design.
Students will make use of [SDL 2](http://libsdl.org/)
as a foundation for their projects.

## Milestone 1

Create a repository on GitHub with a simple program that displays _Hello, world!_
Include a _Makefile_ in your project to build, clean and test the program.

## Milestone 2 

Create a simple program that makes use of SDL.
Place into a GitHub repository.

## Milestone 3 (vgs1)

Define a software system that uses SDL to algorithmically generate a variety of visualizations.
(I recommend working with 2D graphics.)
Put a description of the system in a file _README.md_ in a repository.

## Milestone 4

Carry out an incremental step of development.
Do not use an object-oriented design yet.

## Milestone 5 (vgs2)

Redesign the current state of your system so that it follows an object-oriented approach.

## Milestone 6 (vgs2)

Add Doxygen to your project in order to generate documentation.

## Milestone 7 (vgs3)

Add additional functionality to the system using an object-oriented approach.

## ~~~Milestone 8~~~

<s>Define a second project that has similarities with the first project.
Build a solution for the second project.
As you proceed, identify code it has in common with the first project.
Package this common code as a library with an API,
and have have both projects call into it. </s>
