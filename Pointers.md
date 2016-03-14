## Reading

[Pointers](http://www.cplusplus.com/doc/tutorial/pointers/)

* Address-of operator
* dereference operator
* declaring pointers
* arrays and pointers


## Pointer arithmetic

~~~
int a[] = { 1, 2, 3, 4, 5 };
cout << a[2] << endl;
cout << *(a + 2) << endl;
~~~

## const pointers

~~~
int k = 0;

const int * p = &k;  
// int const * p = &k; // same as above
//*p = 3; // NOT ALLOWED
++p;    // OK

int * const t = &k;
*t = 3; // OK
//++t;    // NOT ALLOWED
~~~

## Pointers to string literals

~~~
const char * s = "hello"; // must be declared const
~~~

## Pointers to pointers

~~~
int k = 3;
int * p = &k;
int **pp = &p;

**pp = 4;
assert(k == 4);
~~~

## Null pointers

~~~
int * p = nullptr; 
int * q = 0;  // same as nullptr
~~~

## Pointers to functions

Demonstrate: declare a function called _round_ that takes a double and returns an int.  Pass this to a function that calls it.
