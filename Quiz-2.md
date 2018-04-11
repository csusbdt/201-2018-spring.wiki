Quiz2 covers the command line material covered in weeks 1 to 2.

_Example programming problem:_

(1) Write code that prompts the user for an integer representing the temperature.  If the user enters a number less than 60, print "cold".  If the user enters a number greater than 85, print "hot".  For all other numbers, print "nice".

_Answer:_

~~~
int t;
cout << "Enter temperature: ";
cin >> t;
if (t < 60) {
    cout << "cold";
} else if (t > 85) {
    cout << hot";
} else {
    cout << "nice";
}
~~~

_Other example questions:_

(2) What is the name of the command for invoking the GNU C++ compiler?

(3) What is the file extension for a C++ source file?

Identify the operator(s) and operand(s) in the expression statement.

~~~
cout << "Hi\n";
~~~

__operators:__

__operands:__


What does `cout` stand for?

What is the name of the function that every C++ program must have?

Identify at least 4 types that one can specify when declaring a variable.

What is the type of the following literal: `2`

What is the type of the following literal: `2.0`

What is the type of the following literal: `'2'`

Express the possible literals that are of type bool.

Name two of the possible scopes for a variable.

What does the following C++ source code print?
~~~
int a = 3;
int b = 2;
int c = 0;
a = c;
b = a;
c = b;
cout << b << endl << a << endl << c << endl;
~~~
