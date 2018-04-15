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
is even and greater than 100 or is odd and less than 50.
Otherwise it prints "bad number".
Solve the problem with a single _if-else_ statement.

_Answer:_

~~~
cout << "Enter a number: ";
int n;
cin >> n;
if (n % 2 == 0 && n > 100 || n % 2 == 1 && n < 50) {
    cout << "good number";
} else {
    cout << "bad number";
}
~~~
