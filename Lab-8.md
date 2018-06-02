## Notes

* [[Classes]]

## Exercise 1: Rectangle class (20 points)

Implement a rectangle class in accordance with the following UML class diagram.

~~~
+---------------------------------------------------+
|                                                   |
|                    Rectangle                      |
|                                                   |
+---------------------------------------------------+
|                                                   |
| - width : double                                  |
| - height : double                                 |
|                                                   |
+---------------------------------------------------+
|                                                   |
| + Rectangle(width : double, height : double)      |
| + area() : double                                 |
| + isSquare() : bool                               |
|                                                   |
+---------------------------------------------------+
~~~

The rectangle class should be useable in the following program.  Include this program in your submitted work.

~~~
int main() {
    Rectangle foo(3, 4);  // Create a rectangle with width of 3 and height of 4.
    Rectangle bar(5, 5);  // Create a rectangle with width of 5 and height of 5.
    cout << "The area of rectangle foo is: " << foo.area() << endl;
    cout << "The area of rectangle bar is: " << bar.area() << endl;
    assert(foo.isSquare() == false);
    assert(bar.isSquare() == true);
    return 0;
}
~~~

## Exercise 2: Number class (20 points)

Implement a number class to represent integers in accordance with the following UML class diagram.

~~~
+---------------------------------------------------+
|                                                   |
|                      Number                       |
|                                                   |
+---------------------------------------------------+
|                                                   |
| - n : int                                         |
|                                                   |
+---------------------------------------------------+
|                                                   |
| + Number(n : int)                                 |
| + setValue(n : int)                               |
| + isPrime() : bool                                |
| + isLucky() : bool                                |
|                                                   |
+---------------------------------------------------+
~~~

The number class represents integers. The integer value it represents is passed into the constructor and stored in member variable _n_. The _setValue_ function takes an integer argument, which it copies into it's private member variable _n_. The _isPrime_ function returns _true_ if member variable _n_ is prime and _false_ if not prime. The _isLucky_ function returns _true_ if the member variable _n_ is divisible by 7.

In the main function of your program, provide test code for the _isPrime_ and _isLucky_ functions. Use assert statements for this purpose. Make sure that your test code executes every line of code in the 2 functions.


## Exercise 3: Probability of a prime number (10 points)

~~~
int countPrimes(const vector<Number> & v);
~~~

Write a function named countPrimes that takes a vector of Number class instances and returns the number of prime numbers in the the vector. Use the Number class you defined in the previous problem. The declaration of countPrimes is given above.

Note: For your code to compile, the _isPrime_ function of your Number class should be declared _const_.

Use the following code for your main function.

~~~
#include <iostream>
#include <vector>
#include <cmath>
#include <cstdlib>
#include <ctime>

int main() {
        srand(time(0));
        const int N = 100;
        vector<Number> v;
        for (int i = 0; i < N; ++i) {
                int r;
                do { r = rand(); } while (r < 2); // Make sure r is not 0 or 1.
                v.push_back(Number(r));
        }
        cout    << "The percentage of primes in [2, " << RAND_MAX << "] is "
                << countPrimes(v) / (double) N 
                << endl;
}
~~~
