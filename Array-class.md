__Problem:__ Implement an IntArray class.

Develop a class named _IntArray_ to be used to store a fixed-size sequence of ints.
The interface to the class should be as follows.

~~~
class IntArray {
public: 
        IntArray(int size);
        ~IntArray();
        int & operator[](int i) const;
        int size() const;
        void fill(int k);

private:
        int len;
        int * data;
};
~~~

Provide an implementation of merge sort that relies on recursion.
Here is the function signature:

~~~
void merge_sort(vector<int> & v)
~~~

__Requirements:__

* correct for all possible cases
* automated test code for typical cases
* automated test code for boundary cases
* code relies on recursion
