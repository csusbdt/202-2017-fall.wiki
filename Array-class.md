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

__Requirements:__

* correct for all possible cases
* automated test code that tests each function
