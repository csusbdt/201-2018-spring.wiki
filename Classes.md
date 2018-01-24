## Classes

Classes is a feature of C++ (as well as many other languages) that let's the programmer define new data types with specially defined functionality that is accessible via the dot operator.  As an example, the following code defines a data type, or class, named _Point_, which is used to represent points in 2-dimensions.  The test code shows how instances of the _Point_ class are created and how _Point_ functionality is invoked through the dot operator.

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
	double distanceFrom(const Point & p) const {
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

	Point * ptr = &p4;
	assert(ptr->getX() == 9);
}
~~~

## Reading

* [Structs](http://www.cplusplus.com/doc/tutorial/structures/) That Web page uses the term _data structures_ to refer to the C/C++ struct feature for defining data types. In my opinion, they should not have used this term because _data structures_ is more commonly used to describe the area in computer science that studies different organizations of data.
* [Classes I](http://www.cplusplus.com/doc/tutorial/classes/)

## Optional Videos

* [CSUSB CSE 201 2016-08-08](https://youtu.be/JrOFCryRRBE)
* [CSUSB CSE 201 2016-05-16](https://www.youtube.com/watch?v=9rodd98Cr9k&t=3m4s)
* [CSUSB CSE 201 2016-08-10](https://youtu.be/YQTVVGVPG9A)

