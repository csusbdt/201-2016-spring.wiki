## Reading

* [Constants](http://www.cplusplus.com/doc/tutorial/constants/)

## Literal Constants

The number 5 in the following code is called a literal constant.

~~~
k = 5;
~~~

The following illustrates how to represent the number 75 using three different bases.

~~~
75         // decimal
0113       // octal
0x4b       // hexadecimal 
~~~

Use __sizeof()__ to determine the size of a variable.

~~~
cout << sizeof(int) << endl; // should print 4

int k;
cout << sizeof(k) << endl; // should print 4

auto n = 2L;  // A suffix of L on an integer literal specifies long int.
cout << sizeof(n) << endl; // should print 8
~~~

## Character and string literals

~~~
char c = 'x';  // character literal

const char * s = "xyz";  // character string literal 

const char * t = "Dear John,\nHow are you?\n" // In a string literal, \n is a newline character.

cout << "\\"; // prints a single backslash

cout << "\""; // prints a single quote character

cout << "This is "  "a single "
        "line of characters\n";

~~~

## Multi-byte characters

~~~
#include <iostream>

using namespace std;

int main() {
        cout << sizeof("hi")         << endl;  //  3 bytes; ascii characters
        cout << sizeof(u8"hi")       << endl;  //  3 bytes; utf8 characters
        cout << sizeof(u8"\xce\xa3") << endl;  //  3 bytes; utf8 characters
        cout << u8"\xce\xa3"         << endl;  //  prints greek letter sigma
        cout << sizeof(u"hi")        << endl;  //  6 bytes; char16_t characters
        cout << sizeof(U"hi")        << endl;  // 12 bytes; char32_t characters
        cout << sizeof(L"hi")        << endl;  // 12 bytes; wchar_t characters
}
~~~

## Constants

~~~
cout << 2 * 3.1415926 * r << endl;

const double pi = 3.1415926;
cout << 2 * pi * r << endl;

#define PI 3.1415926
cout << 2 * PI * r << endl;
~~~

