## Reading

[Preprocessor Directives](http://www.cplusplus.com/doc/tutorial/preprocessor/)

~~~
#include <iostream>
#include <cassert>

using namespace std;

int main() {
	#define SIZE 10

	#ifdef SIZE
	cout << "Size defined as " << SIZE << endl;
	#endif

	#undef SIZE

	#ifdef SIZE
	cout << "This doesn't print." << endl;
	#endif

	#ifndef SIZE
	cout << "Size not defined." << endl;
	#endif

	#if SIZE
	cout << "This doesn't print." << endl;
	#else
	cout << "Size not defined." << endl;
	#endif
}
~~~
