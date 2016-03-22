## Reading

[Other data types](http://www.cplusplus.com/doc/tutorial/other_data_types/) (omit unions)

## Type aliases

~~~
typedef int * pint;
using pint = int *;
~~~

## Enumerated types

~~~
#include <iostream>
#include <cassert>

using namespace std;

int main() {
        enum Temperature { cold, warm, hot } t1, t2;

        t1 = cold;
        t2 = warm;
        Temperature t3 = hot;

        assert(t1 == 0);
        assert(t2 == 1);
        assert(t3 == 2);

        enum Day { Sunday = 1, Monday, Tuesday, Wednesday, Thursday, Friday, Saturday };
        Day d1 = Sunday;
        Day d2 = Wednesday;

        assert(d1 == 1);
        assert(d2 == 4);
}
~~~
