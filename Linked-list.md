Problem: Implement a linked list of integers (datatype 'int') in C++ using an object-oriented approach.

There should be three classes: Link, LinkedList, ListIterator.  The Link class includes 3 member variables: a variable to store an int, a variable to store a pointer to the previous link in the list, and a variable to store a pointer to the next link in the list.  If a link has no previous link, then its previous link pointer should be set to zero. Do the same for the next link pointer.

Develop automated tests for your linked list.  You should implement the following as member functions to the linked list class.

* List() -- constructor
* ~List() -- destructor
* operator=(const List & other) -- assignment operator: overwrites the list with the contents from the given list
* size()  -- returns the number of elements in the list
* begin() -- return a list iterator that points to the first element in the list
* end() -- return a list iterator that points to one past the end of the list

* push_back(int n)  -- add integer n to the end of the list
* push_front(int n) -- add integer n to the front of the list
* pop_back() -- remove the last element from the list
* pop_front() -- remove the first element from the list
* front() -- return a list iterator that points to the first element in the list
* back() -- return a list iterator that points to the last element in the list

See [Linked List](http://www.cplusplus.com/reference/list/list/] for a description of linked list from the standard library.

