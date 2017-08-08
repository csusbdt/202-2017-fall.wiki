__Problem:__ Implement a doubly linked list of _int_ using an object-oriented approach.

Your implementation should include the following three classes:

* List
* Link
* ListIterator

The C++ standard library already contains a doubly linked list that is implemented as a template class.
Normally ,you would just use the built-in list class.
However, for the purpose of learning the C++ language and to prepare for the Data Structures course,
you should develop your own implementation.
But do not implement your list class as a template class to contain instances of an arbitrary data type; 
instead, implement it as an ordinary class to contain only ints.

See [Linked List](http://www.cplusplus.com/reference/list/list/) for a description of linked list from the standard library.

You don't need to implement all the functions that belong to the list class from the standard library.
You need to implement only the following functions.

* constructor
* destructor
* assignment operator
* size function
* empty function
* begin function
* end function
* push_back function
* push_front function
* pop_back function
* pop_front function
* insert function
* erase function

For the erase function, you don't need to erase a range, just erase a single link pointed to by a list iterator.
So you erase function would have the following signature:

~~~
ListIterator List::erase(ListIterator position)
~~~

Develop automated tests for your list implementation.


