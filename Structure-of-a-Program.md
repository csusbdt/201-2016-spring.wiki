## Reading

[Structure of a Program](http://www.cplusplus.com/doc/tutorial/program_structure/)

~~~
/*
    Comments are ignored by the compile;
    they are meant to be read by humans.
    This is an example of a multi-line comment.
*/
#include <iostream>

using namespace std;

int main() {
    // This is another example of a comment.
    cout << "Hello.\n";
}
~~~

Spaces and line breaks increase readability.

~~~
// This is a valid program, equivalent to the one above.
// Line breaks and spaces are for improving readability;
// the compiler skips over them.
// However, the line break after the include statement is needed.
// Also, the space between "int" and "main" is also needed.
#include <iostream>
using namespace std;int main(){cout<<"Hello.\n";}
~~~

If you don't _use_ the std namespace, then you need to prefix
identifiers from that namespace with _std::_  See the following.

~~~
#include <iostream>

int main() {
    std::cout << "Hello.\n";
}
~~~


