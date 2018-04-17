Quiz2 covers the command line material covered in weeks 1 to 3.

_Example question:_

What does the following code print when it runs.

~~~
int i = 0;
int j = 2;
int k = ++i + 2 + j++;
cout << k - 1;
~~~

_Answer:_

~~~
4
~~~

_Example question:_

Write C++ code that prompts the user to enter an integer.
The program then prints "good number" if the number
is less than 100 or is divisible by 5 and less than 5000.
Otherwise it prints "bad number".
Solve the problem with a single _if-else_ statement.

_Answer:_

~~~
cout << "Enter a number: ";
int n;
cin >> n;
if (n < 100 || n % 5 == 0 && n < 5000) {
    cout << "good number";
} else {
    cout << "bad number";
}
~~~

_Example question:_

Write code that prints a random number between 75 and 125, inclusive.

_Answer:_

~~~
cout << 75 + rand() % 51;
~~~
