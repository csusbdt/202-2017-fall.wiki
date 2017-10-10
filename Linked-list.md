__Problem:__ Implement a doubly linked list of _int_ using an object-oriented approach.

Your implementation should include the following three classes:

* List
* Link
* ListIterator

The C++ standard library already contains a doubly linked list that is implemented as a template class.
Normally, you would just use the built-in list class.
However, for the purpose of learning the C++ language and to prepare for the Data Structures course,
you should develop your own implementation.
But do not implement your list class as a template class to contain instances of an arbitrary data type; 
instead, implement it as an ordinary class to contain only ints.

See [Linked List](http://www.cplusplus.com/reference/list/list/) for a description of linked list from the standard library.

You don't need to implement all the functions that belong to the list class from the standard library.
You need to implement only the following functions for the List class.

* constructor (initializes a new empty list)
* destructor (deletes all links in the list)
* empty function (returns true if the list contains no links)
* push_back function (creates a new link and attaches to the end of the list)
* push_front function (creates a new link and attaches to the front of the list)
* size function (returns the number of links in the list)
* pop_back function (removes the last link from the list and deletes it)
* pop_front function (removes the first link from the list and deletes it)
* begin function (returns a list iterator pointing to the first link)
* end function (returns a list iterator set to nullptr)
* insert function (inserts a new link in front of the link pointed to by an iterator passed into the function)
* erase function (removes the link pointed to by an iterator passed into the function and deletes the link)

For the erase function, you don't need to erase a range, just erase a single link pointed to by a list iterator.
So you erase function would have the following signature:

~~~
ListIterator List::erase(ListIterator it)
~~~

The erase function returns an iterator that points to the link that came before the deleted link.
If the resulting list is empty, then erase returns an end iterator.

For the ListIterator class, you should implement the following functions.

* constructor
* prefix increment operator
* prefix decrement operator
* dereference operator

The increment and decrement functions of the ListIterator class should have the following signatures.

~~~
ListIterator & operator++()
ListIterator & operator--()
~~~

The dereference operator should have the  with the following signature.

~~~
int & operator*()
~~~

The dereference operator of the list iterator class allows code to read and modify the value of the link it points to.

For the Link class, you should implement the following functions.

* constructor

Develop automated tests for your list implementation. Test thoroughly.

__Requirements:__

* The code satisfies the course readability criteria. (See [[Syllabus]].)
* The program runs correctly for all possible cases.
* The project includes automated test code for typical cases.
* The project includes automated test code for boundary cases.
* The code is organized into List, Link and ListIterator classes.
* The code includes implementations of the functions given above.
* The test code tests every function.
* Project files are in a GitHub repository.
* The repository contains no derived files such as _a.out_ or
other unnecessary files such as _.DS_Store_.

