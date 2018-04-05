Quiz2 covers the command line material covered in week 2.

_Example question:_

Write code that prompts the user for an integer representing the temperature.  If the user enters a number less than 60, print "cold".  If the user enters a number greater than 85, print "hot".  For all other numbers, print "nice".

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
