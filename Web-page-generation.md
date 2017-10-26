OMIT THIS ASSIGNMENT

__Problem:__ Write a console program in C++ that generates an index file that provides links to the html files in a directory.  

To better understand this problem statement, consider that you have a folder named _animals_ that contains the following files:

* cat.html
* dog.html
* horse.html
* index.cpp
* a.out

Assume index.cpp compiles to a.out.
When you run a.out from within the animals directory, 
it writes (or overwrites) a file named _index.html_ with the following contents.

~~~
<ul>
<li><a href="cat.html">cat</a></li>
<li><a href="dog.html">dog</a></li>
<li><a href="horse.html">horse</a></li>
</ul>
~~~

When you open this file in a browser, you can follow links to the 3 html files in the animals folder. Notice that the program omits files that do not end with _.html_.

To solve this problem, you need to get information from the operating system about the file system.
Specifically, you need to get a list of file names for a directory. 
One way to do this is to pipe in the output of running `ls`.
There are many different ways to write this program.
The solution I devised used the following features from the C++ standard library.

From [&lt;cstdio.h&gt;](http://www.cplusplus.com/reference/cstdio/):

* popen (to run the ls command and obtain its output through an input stream)
* fscanf (for reading from the pipe)
* strlen
* strcmp

From [&lt;fstream&gt;](http://www.cplusplus.com/reference/fstream/):

* fstream (for writing index.html)

Do not look up a solution for this problem on the internet.  Instead, spend your energy becoming familiar with the input/output facilities in the standard library and doing lots of experiments.  Devise your own solution based on this research without looking at the solution provided by others.

__Requirements:__

* The code satisfies the course readability criteria. (See [[Syllabus]].)
* The program runs correctly for all possible cases.
* The program generates links only to files in the current folder that end with _.html_
* The resulting HTML file displays correctly in browser and the links work.
* The project includes a test directory with a mix of files that end with and do not end with _.html_.
* If index.html exists in the current folder, the program overwrites it.
* If index.html doesn't exist in the current folder, the program creates it.
* Project files are in a GitHub repository.
* The repository contains no derived files such as _a.out_ or
other unnecessary files such as _.DS_Store_.
