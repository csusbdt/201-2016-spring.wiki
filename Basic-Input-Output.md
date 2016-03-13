## Reading

[Basic Input/Output](http://www.cplusplus.com/doc/tutorial/basic_io/)

## Streams

* cin
* cout
* cerr

Redirection of standard output stream to a file:
~~~
./a.out > output.txt
~~~

Redirection of standard input stream from a file:
~~~
./a.out < input.txt
~~~

Redirection of standard err stream to a file:
~~~
./a.out 2> error.txt
~~~

Use __getline__ to read in an entire line. 

Use __stringstream__ to convert a string into a stream.

~~~
#include <iostream>
#include <sstream>
#include <cassert>

using namespace std;

int main() {
    stringstream ss("Amount: 4");
    string s;
    int i;
    ss >> s;
    assert(s == "Amount:");
    ss >> i;
    assert(i == 4);
    cout << "All tests passed." << endl;
}
~~~
