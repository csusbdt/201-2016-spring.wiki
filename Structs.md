## Reading

[Data structures](http://www.cplusplus.com/doc/tutorial/structures/)

~~~
#include <iostream>
#include <cassert>

using namespace std;

int main() {
    struct Point1 {
        int x;
        int y;
    };
    Point1 p1;
    p1.x = 1;
    p1.y = 2;
    assert(p1.x + p1.y == 3);

    // Pointers to structs.
    Point1 * ptr = &p1;
    assert(ptr->x + ptr->y == 3);
    assert((*ptr).x + (*ptr).y == 3);

    struct Point2 {
        int x;
        int y;
    } p2;
    p2.x = 1;
    p2.y = 2;
    assert(p2.x + p2.y == 3);

    struct {
        int x;
        int y;
    } p3;
    p3.x = 1;
    p3.y = 2;
    assert(p3.x + p3.y == 3);

    struct {
        int x;
        int y;
    } a[2];
    a[0].x = 1;
    a[0].y = 2;
    a[1].x = 3;
    a[1].y = 4;
    assert(a[0].x + a[0].y + a[1].x + a[1].y == 10);
}
~~~
