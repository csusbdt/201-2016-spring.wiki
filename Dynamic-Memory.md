## Reading

[Dynamic Memory](http://www.cplusplus.com/doc/tutorial/dynamic/)

## Operators new and new[] (and delete and delete[])

~~~
int * p = new int;
...
delete p;

int * q = new int[100];
...
delete [] q;
~~~

Failure to allocate memory with new normally throws an exception; use (nothrow) to disable this exception.

~~~
int * p = new (nothrow) int[BIG];
if (p == nullptr) {
    // Insufficient memory!
}
~~~

## In C ...

In the C language, one uses malloc, calloc, realloc and free to allocate and free memory.


