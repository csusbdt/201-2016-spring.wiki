## Reading

[Overloads and Templates](http://www.cplusplus.com/doc/tutorial/functions2/)

## Overloaded functions

Functions with the same name but differ in their parameters.

## Function templates

~~~
#include <iostream>

using namespace std;

template <class T> T sum(T a, T b) {
    return a + b;
}

int main() {
    cout << sum<int>(3, 4) << endl;
    cout << sum<double>(3.1, 4.1) << endl;
}
~~~

