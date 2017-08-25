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
You need to implement only the following functions.

* constructor (initializes a new empty list)
* destructor (deletes all links in the list)
* size function (returns the number of links in the list)
* empty function (returns true if the list contains no links)
* begin function (returns an iterator pointing to the first link)
* end function (returns an iterator set to nullptr)
* push_back function (creates a new link and attaches to the end of the list)
* push_front function (creates a new link and attaches to the front of the list)
* pop_back function (removes the last link from the list and deletes it)
* pop_front function (removes the first link from the list and deletes it)
* insert function (inserts a new link in front of a given link)
* erase function (removes a given link and deletes it)

For the erase function, you don't need to erase a range, just erase a single link pointed to by a list iterator.
So you erase function would have the following signature:

~~~
Iterator List::erase(ListIterator position)
~~~

The erase function returns an iterator that points to the link that came before the deleted link.
If the resulting list is empty, then erase returns an end iterator.

Develop automated tests for your list implementation. Test thoroughly.
