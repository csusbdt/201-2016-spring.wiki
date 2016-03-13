## Reading

[Arrays](http://www.cplusplus.com/doc/tutorial/arrays/)

## Example

~~~
#include <iostream>

using namespace std;

int main() {
    int a[] { 1, 2, 3, 4, 5 };

    for (int k : a) {  // Valid in c++11.
        cout << k << endl;
    }
}
~~~
