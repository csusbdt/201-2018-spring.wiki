## Variables

A variable names of a portion of memory that represents a value.

Variable names start with a letter or an underscore.  After the first character, variable names may also include digits.  Reserved words can not be used for variable names:  these include _for_, _if_, _while_ and other names that are part of the C++ language.  See [Variables and Types](http://www.cplusplus.com/doc/tutorial/variables/) for a list of reserved words.

All programmer-chosen identifiers, which includes variable names, are case sensitive.  This means `Alice` and `alice` are different names.

## Types

An item of data used in a program has a _type_. The fundamental data types that we will use in this course are as follows.

 type  | typical size in bytes
-------|----------------------
int    | 4 bytes
char   | 1 byte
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

## Constant literals

The number 16 in the following code is called a literal constant.

~~~
k = 16;
~~~

The following illustrates how to represent the number 16 using three different bases.

~~~
16        // decimal      -- base 10
020       // octal        -- base 8
0x10      // hexadecimal  -- base 16

cout << 16;   // Prints "16".
cout << 020;  // Prints "16".
cout << 0x10; // Prints "16".
~~~

WARNING: if you precede an integer literal with a zero, the compiler assumes it's an octal value.  This could lead to bugs.

## Representing constants with identifiers

Constants are named in 2 different ways.  First, there is the old fashioned preprocessing directive from the C language.

~~~
#define PI 3.1415926
double area = PI * r * r;
~~~

Second, there is the newer C++ approach using the keyword _const_.

~~~
const double pi = 3.1415926;
double area = pi * r * r;
~~~

Constants defined in the preprocessing step are often in ALL CAPS.

## Strings

A string is not a primitive datatype; it is a complex datatype.  The dot operator is used with complex datatypes to access functionality of that datatype. The code below illustrates how to declare strings and work with them.

~~~
#include <iostream>

using namespace std;

int main () {
  string s = "hi"; // Declares a string s and initializes it to "hi".
  string t;        // Declares a string t and initializes it to empty.

  cout << s.size();  // Prints "2".
  cout << t.size();  // Prints "0".

  s += " bob";
  cout << s;  // Prints "hi bob".

  // Use substr(start_index, number_of_chars) to extract substrings.
  cout << s.substr(3, 0); // Prints "bo".
  return 0;
}
~~~

Study the above sample code and make sure you understand each line of code.

The type _char_ is a primitive type; it represents a single byte that can be treated as a character (letter, number, punctuation).  Strings are made up of sequences of chars.

Character literals are demarcated with apostrophes.

~~~
char c = 'x';
~~~

String literals are demarcated with quotes.

~~~
string s = "xyz";  
~~~

Special characters -- such as the new line character -- start with a backslash and are followed by one or more other characters.

~~~
string t = "Dear John,\nHow are you?\n"; // '\n' is a newline character.
~~~

To include a backslash in a string you need to escape it with a backslash.

~~~
cout << "\\"; // prints a single backslash
~~~

To include a quote in a string you need to escape it with a backslash.

~~~
cout << "\""; // prints a single quote character
~~~

String literals can be spread out into multiple chunks across multiple lines.

~~~
cout << "This is "  "a single "
        "line of characters\n";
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
* [Constants][3]

[1]: http://www.cplusplus.com/doc/tutorial/variables/
[2]: http://www.cplusplus.com/doc/tutorial/operators/
[3]: http://www.cplusplus.com/doc/tutorial/constants/

## Optional Videos

* [2016-06-29](https://youtu.be/zgqESvsiNow)
* [2016-07-06](https://youtu.be/6BZ1qKHLMpY)
