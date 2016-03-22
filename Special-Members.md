## Reading

[Special Members](http://www.cplusplus.com/doc/tutorial/classes2/)

## Default constructor

Start with the following. 

~~~
#include <iostream>
#include <cassert>

using namespace std;

class Rectangle {
public: 
        double h;
        double w;
        double area() const { return h * w; }
};

int main() {
        Rectangle r;
        r.h = 2;
        r.w = 3;
        assert(r.area() == 6);
}
~~~

Add a constructor that takes arguments and observe the compilation error. Implement a no-argument constructor to solve problem.  Print "constructor" inside the constructor to see it run.

## Destructor

Add a destructor and print "destructor" to see it run.

## Copy constructor

~~~
Rectangle(const Rectangle & r) : w(r.w), h(r.h) { 
    cout << "copy constructor" << endl; 
}
~~~

## Copy assignment

~~~
Rectangle & operator=(const Rectangle & r) {
    cout << "copy assignment" << endl;
    w = r.w;
    h = r.h;
    return *this;
}
~~~

