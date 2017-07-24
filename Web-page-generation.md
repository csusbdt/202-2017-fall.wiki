Write a console program in C++ that generates a linkable list to the html files in a directory specified on the command line.  For example, suppose that directory _sam_ contains _cat.html_ and _dog.html_, the program would then write the following into a file named _index.html_.

~~~
<ul>
<li><a href="cat.html">cat</a></li>
<li><a href="dog.html">dog</a></li>
</ul>
~~~

To solve this problem, you need to get information from the operating system about the file system.
Specifically, you need to get a list of file names for the specified directory. 
One way to do this is to pipe in the output of running `ls dirname`.
I used the following C++ language elements to do this.

* popen (to run the ls command and establish pipe)
* fscanf (for reading from the pipe)
* strlen
* strcmp
* fstream (for writing index.html)

There are many ways to solve the problem; some of them do not include the above language elements.
