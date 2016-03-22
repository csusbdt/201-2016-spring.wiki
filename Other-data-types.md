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

        enum Day { sunday = 1, monday, tuesday, wednesday, thursday, friday, saturday };
        Day d1 = sunday;
        Day d2 = wednesday;

        assert(d1 == 1);
        assert(d2 == 4);
}
~~~

## Enum class

~~~
// Compile with -std=c++11
#include <iostream>
#include <cassert>

using namespace std;

int main() {
        enum class Day { sunday = 1, monday, tuesday, wednesday, thursday, friday, saturday };
        Day d1 = Day::sunday;
        Day d2 = Day::wednesday;

        assert(d1 == Day::sunday);
        assert(d2 == Day::wednesday);
}
~~~
