## Reading

[Overloads and Templates](http://www.cplusplus.com/doc/tutorial/functions2/)

## Overloaded functions

~~~
#include <iostream>

using namespace std;

int sum(int a, int b) {
    return a + b;
}

double sum(double a, double b) {
    return a + b;
}

int main() {
    cout << sum(3, 4) << endl;
    cout << sum(3.1, 4.1) << endl;
}
~~~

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
    cout << sum(3.1, 4.1) << endl;  // automatic template parameter deduction
}
~~~

