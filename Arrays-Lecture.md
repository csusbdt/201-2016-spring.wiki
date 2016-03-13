## Reading

[Arrays](http://www.cplusplus.com/doc/tutorial/arrays/)

## Single dimensional arrays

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

## Multi-dimensional arrays

~~~
#include <iostream>
#include <cassert>

using namespace std;

int main() {
    int a[3][4] { };

    for (int r = 0; r < 3; ++r) {
        for (int c = 0; c < 4; ++c) {
            assert(a[r][c] == 0);
        }
    }
}
~~~
