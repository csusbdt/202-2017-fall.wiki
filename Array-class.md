__Problem:__ Generalize the IntArray class so that it is a template class Array<T>.

Develop a template class named _Array_ to be used to store a fixed-size sequence of objects of type _T_.
This is a generalization of the IntArray class you implemented already.

Develop test code that illustrates subclassing and polymorphism.
Do this by defining and using the following three classes.

~~~
class Animal {
public:
    virtual string speak() const = 0;
};

class Cat : public Animal {
public: 
        virtual string speak() const;
};

class Dog : public Animal {
public: 
        virtual string speak() const;
};
~~~

Then create an Array of animal pointer for testing.

~~~
Array<Animal *> a;
~~~

In your test code, call the speak function through an animal pointer.

~~~
cout << a[2]->speak() << endl;  // Prints "meow" or "woof".
~~~

__Requirements:__

* The code satisfies the course readability criteria. (See [[Syllabus]].)
* Program runs correctly for all possible cases.
* The project includes automated test code that tests each function.
* The test code uses `Array<Animal *>` to store pointers to Cat and Dog instances and calls a _speak_ function to illustrate inheritance and polymorphism.
* Project files are in a GitHub repository.
* The repository contains no derived files such as _a.out_ or other unnecessary files such as _.DS_Store_.
