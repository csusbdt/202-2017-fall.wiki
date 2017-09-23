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
        int * begin();
        int * end();

private:
        int len;
        int * data;
};
~~~

Use the following main function to test your implementation.

~~~
int main(int argc, char * args[]) {
        IntArray a(3);
        a[0] = 10;
        a[1] = 11;
        a[2] = 12;
        assert(a[0] == 10);
        assert(a[1] == 11);
        assert(a[2] == 12);
        assert(a.size() == 3);
        a.fill(5);
        assert(a[0] == 5);
        assert(a[1] == 5);
        assert(a[2] == 5);
        a[0] = 3;
        a[1] = 1;
        a[2] = 2;
        sort(a.begin(), a.end());
        assert(a[0] == 1);
        assert(a[1] == 2);
        assert(a[2] == 3);
        int * it = a.begin();
        assert(*it == 1);
        ++it;
        assert(*it == 2);
        ++it;
        assert(*it == 3);
        ++it;
        assert(it == a.end());

        cout << "All tests passed." << endl;
}
~~~

Maintain your code in a GitHub repository.
Include a _.gitignore_ file to keep derived files (such as a.out) 
and other unnecessary files (such as .DS_Store) out of the repository.

__Requirements:__

* The code satisfies the course readability criteria. (See [[Syllabus]].)
* The supplied main function prints "All tests passed" for your implementation.
* Project files are in a GitHub repository.
* The repository contains no derived files such as _a.out_ or
other unnecessary files such as _.DS_Store_.
