## Variables

A variable names of a portion of memory that represents a value.

Variable names start with a letter or an underscore.  After the first character, variable names may also include digits.  Reserved words can not be used for variable names:  these include _for_, _if_, _while_ and other names that are part of the C++ language.  See [Variables and Types](http://www.cplusplus.com/doc/tutorial/variables/) for a list of reserved words.

All programmer-chosen identifiers, which includes variable names, are case sensitive.  This means `Alice` and `alice` are different names.

## Types

An item of data used in a program has a _type_.   The fundamental data types that we will use in this course are as follows.

 type  | typical size in bytes
-------|----------------------
char   | 1 byte
int    | 4 bytes
double | 8 bytes
bool   | 4 bytes (because it's an int)

Use __sizeof()__ to determine the size of a variable in bytes.

~~~
cout << sizeof(int) << endl;  // normally prints 4

int k;
cout << sizeof(k) << endl;  // normally prints 4
~~~

## Variable initialization

There are various ways to initialize variables; the following shows one way and contrasts with an uninitialized variable.

~~~
#include <iostream>

using namespace std;

int main () {
  int k = 3;  // Declares an integer k and initializes it to 3.
  int n;      // Declares an integer n with an undetermined value.

  cout << k;  // prints 3
  cout << n;  // output undetermined
  return 0;
}
~~~

## Assignment operator

Declare an integer k and assign a value of 3 to it.

~~~
int k;
k = 3;
~~~

Declare an integer n and assign the value represented by k to it.

~~~
int n;
n = k;
~~~

## Arithmetic operators

The following show several examples of addition and substraction.

~~~
int k = 3;
k = k + 1; // k becomes 4.
k += 2;    // k becomes 6.
k -= 2;    // k becomes 4
++k;       // k becomes 5.
k++;       // k becomes 6.
--k;       // k becomes 5.
k--;       // k becomes 4.
~~~

Here are examples of the pre-increment and post-increment operators.

~~~
int k = 7;
cout << ++k;  // Prints 8 because increment is done before k is used.
cout << k++;  // Prints 8 because increment is done after k is used.
cout << k;    // Prints 9.
~~~

Here are some examples of multiplication and division.

~~~
int n = 2;
n = n * 2;  // n becomes 4
n *= 2;     // n becomes 8
n /= 2;     // n becomes 4
~~~

It's important to keep in mind the difference between floating point division and integer division.  If either the left-hand side or the right-hand side of a division are floating point numbers, then you get floating point division. In floating point division, the fractional component is retained.

~~~
cout << 5 / 2.0; // Prints 2.5 
~~~

If the left-hand side and right-hand side of a division are both integers, then you get integer division. In integer division, the fractional component is discarded.

~~~
cout << 5 / 2;   // Prints 2 
~~~

Use the modulo operator _%_ to get the remainder from integer division.

~~~
cout << 5 % 2;  // Prints 1 because 5 divided by 2 produces a remainder of 1.
~~~

See table in [Operators](http://www.cplusplus.com/doc/tutorial/operators/) for operator precedence.

## Additional Reading

* [Variables and Types][1]
* [Operators][2]

[1]: http://www.cplusplus.com/doc/tutorial/variables/
[2]: http://www.cplusplus.com/doc/tutorial/operators/

## Optional Videos

* [2016-06-29](https://youtu.be/zgqESvsiNow)
* [2016-07-06](https://youtu.be/6BZ1qKHLMpY)
