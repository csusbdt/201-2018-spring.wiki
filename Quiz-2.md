Quiz2 covers the material in weeks 1 to 2.

___Example problems:___

(1) What is the name of the command for invoking the GNU C++ compiler?

(2) What is a commonly used file extension for a C++ source file?

(3) Identify the operator(s) and operand(s) in the following expression statement.

~~~
cout << "Hi\n";
~~~

_operators:_

_operands:_


(4) What does `cout` stand for?

(5) What is the name of the function that every C++ program must have?

(6) Identify at least 4 types that one can specify when declaring a variable.

(7) What is the type of the following literal: `2`

(8) What is the type of the following literal: `2.0`

(9) What is the type of the following literal: `'2'`

(10) Express the possible literals that are of type bool.

(11) Name two of the possible scopes for a variable.

(12) What does the following C++ source code print?

~~~
int a = 3;
int b = 2;
int c = 0;
a = c;
b = a;
c = b;
cout << b << endl << a << endl << c << endl;
~~~

(13) Write code that prompts the user for an integer representing the temperature.  If the user enters a number less than 60, print "cold".  If the user enters a number greater than 85, print "hot".  For all other numbers, print "nice".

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





___Answers:___

(1) g++ (or c++)

(2) .cpp

(3) _operators:_ <<  _operands:_ cout  and  "Hi\n"

(4) standard output stream

(5) main

(6) int, float, char, bool

(7) int

(8) float

(9) char

(10) true and false

(11) local and global

(12) 
~~~
0
0
0
~~~

(13) 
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

