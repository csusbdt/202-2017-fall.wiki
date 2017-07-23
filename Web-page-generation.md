Write a console program in C++ that generates a linkable list to the html files in a directory specified on the command line.  For example, suppose that directory _sam_ contains _1.html_ and _2.html_, the program would then write the following into its standard output stream.

~~~
<ul>
<li><a href="1.html">1</a></li>
<li><a href="2.html">2</a></li>
</ul>
~~~

To solve this problem, you need to get information from the operating system about the file system.
Specifically, you need to get a list of file names for the specified directory. 
One way to do this is to pipe in the output of running `ls sam` into a an instance of `stringstream`.
Use the `popen` command to establish the pipe.
