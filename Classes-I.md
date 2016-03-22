## Reading

[Classes I](http://www.cplusplus.com/doc/tutorial/classes/)

~~~
#include <iostream>
#include <cmath>
#include <cassert>

using namespace std;

class Point {
public: 
        Point() : x(0), y(0) {}
        Point(double x) : x(x), y(0) {}
        Point(double x, double y) : x(x), y(y) {}
        double getX() const { return x; }
        double getY() const { return y; }
        void setX(double x) { this->x = x; }
        void setY(double y) { this->y = y; }
        double distanceFromOrigin() const { return sqrt(x * x + y * y); }
        double distanceFrom(Point & p) const {
                return sqrt((x - p.x) * (x - p.x) + (y - p.y) * (y - p.y));
        }
private:
        double x;
        double y;
};

int main() {
        Point p1;
        p1.setX(0);
        p1.setY(3);
        assert(p1.distanceFromOrigin() == 3);

        Point p2(4, 0);
        assert(p1.distanceFrom(p2) == 5);

        Point p4 = 9;
        assert(p4.getX() == 9);
        assert(p4.getY() == 0);
}
~~~
