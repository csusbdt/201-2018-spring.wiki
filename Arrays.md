## Single dimensional arrays

An array is a sequence of values stored in computer memory.  The following code shows one way to declare an array _a_ and initialize it to store the integers 3, 22, 5, 14 and 6 in that order.

~~~
int a[] = { 3, 22, 5, 14, 6 };
~~~

Values in the array are indexed starting with 0.  So for the above example, the value in position 0 is 3, the value in position 1 is 22, the value in position 2 is 5, and so on.

You can access the values in an array using the syntax `a[i]` where _i_ is an integer greater than or equal to 0 and less than the number of values in the array.  The following code will print all of the values of the example array give above.

~~~
cout << a[0];  // prints 3
cout << a[1];  // prints 22
cout << a[2];  // prints 5
cout << a[3];  // prints 14
cout << a[4];  // prints 6
~~~

Often, one uses a loop to access the values in an array.  The following code shows an alternative way to print the 5 values in the array _a_ given above using a _for_ loop. Notice that the index is now an integer variable rather than a integer literal.

~~~
for (int i = 0; i < 5; ++i) {
    cout << a[i];
}
~~~

Arrays can also be created without being initialized.  For example, the following code create an array _b_ of double precision floating point numbers of size 40.

~~~
double b[40];
~~~

If you want to initialize the values of _b_ to zeros, you could use the following statement.

~~~
double b[40] = { 0 };
~~~

You can change the values in an array using the assignment operator.  The following illustrates how to assign the value 3.14 to position 3 in array _b_.

~~~
b[3] = 3.14;
~~~

## Multi-dimensional arrays

In addition to arrays with one dimension, you can also have arrays of 2 or more dimensions.  The following illustrates how to define a 2-dimensional array _a_ of _int_ initialized to all zeros.  In this example, _a_ has 30 rows and 40 columns.

~~~
int a[30][40] = { 0 };  // 30 rows, 40 columns
~~~

The following code checks that each value in _a_ is a zero.

~~~
#include <iostream>
#include <cassert>

using namespace std;

int main() {
    int a[30][40] = { 0 };

    for (int r = 0; r < 30; ++r) {
        for (int c = 0; c < 40; ++c) {
            assert(a[r][c] == 0);
        }
    }
    return 0;
}
~~~

## Additional reading

* [Arrays](http://www.cplusplus.com/doc/tutorial/arrays/)

## Optional Videos

* [C++ arrays for beginners, May 12, 2016](https://youtu.be/UQbp8hroVjI)
* [Lecture 8b](https://youtu.be/ZwYwUAah4bk)
* [Lecture 10](https://youtu.be/54Fy792Mtfs)
* [Lecture 11](https://youtu.be/q37HRp5YusE)
