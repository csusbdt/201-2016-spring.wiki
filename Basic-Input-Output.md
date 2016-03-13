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

using namespace std;

int main() {
    stringstream ss("here we are");
    string s;
    ss >> s;
    assert(s == "here");
    ss >> s;
    assert(s == "we");
    ss >> s;
    assert(s == "are");
}
~~~
