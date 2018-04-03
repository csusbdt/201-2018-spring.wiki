## Notes

* [[Loops]]

## Exercise 1: Modulo operator (10 points)

Write a C++ program that prompts the user for an integer. The program reads the integer and displays "even number" if the number is even or "odd number" if the number is odd.

Hint: use the modulo operator (%)

## Exercise 2: Complex boolean expressions (10 points)

Write a program that prompts the user to enter an integer.
The program then prints "good number" if the number
is even and greater than 100 or is odd and less than 50.
Otherwise it prints "bad number".
Solve the problem with a single _if-else_ statement.

## Exercise 3: Random integers (10 points)

Write a program that prints a random integer.

The C++ standard library contains a pseudo random number generator that you can use to solve this problem. The function _rand_ returns a pseudo random number. To use _rand_ in your programs, you need to include the cstdlib header as follows.

~~~
#include <cstdlib>
~~~

The function _rand_ will return the same sequence of values for a given seed. You can change the sequence of values it returns by changing the seed as follows.

~~~
srand(719);  // Seed the random number generator with 719.
~~~

The following is an example of how you can use the return value of _rand_.

~~~
cout << rand();
~~~

You can vary the seed passed into _srand_ by calling the time function. Calling the time function with 0 as an argument produces the number of seconds from a given epoch (January 1, 1970 by convention). The following code shows how to seed _rand_ with this time.

~~~
srand(time(0));
~~~

To use the _time_ function in your program, you need to include the ctime header as follows.

~~~
#include <ctime>
~~~

You'll need to call srand with the time function in order to get a different random number each time you run the program.

## Exercise 4: 'While' Loops (10 points)

Write a C++ program that prints every integer between 330 and 550, inclusive.  Use a _while_ loop.

## Exercise 5: 'Do While' Loops (10 points)

Provide a solution to the previous exercise that uses a _do-while_ loop.

## Exercise 6: 'For' Loops (10 points)

Provide a solution to the previous exercise that uses a _for_ loop.

## Exercise 7: Guess-the-Number Game (10 points)

Write a program that implements Guess-the-Number game. The program should enter a loop that starts by printing "What year did Pakistan achieve independence?" After printing this, it reads the user response. (Use cin >> n to read the user response.) If the user enters a value less than 1947, the program prints "too early" and continues the loop. If the user enters a number larger than 1947, the program prints "too late" and continues the loop. If the user enters the number 1947, the program prints "you got it" and then terminates. 

## Exercise 8: Random integers (10 points)

Write a program that generates a list of 100 random integers in [0, 100), which means between 0 and 99 inclusive.

Save the program output by redirecting the standard output stream to a file. To do this, run the program as follows.

~~~
./a.out > numbers.txt
~~~

Open numbers.txt in a text editor to see the result.

## Exercise 9: Detecting prime numbers (10 points)

Write a console program that asks the user to enter an integer greater than 1. The program determines if the number entered is prime and writes a message to standard output stream stating whether the number is prime or not. For example, if the user enters 42, the program displays "42 is not prime." If the user enters 47, the program displays "47 is prime."

Be sure to test your program's output with 8 different numbers. It is important to test your program's output after compiling it to make sure that your code is correct. Document these test cases at the bottom of your code, showing the input and output of each. Example:

~~~~
/*
n      result
1      prime
2      not prime
3      prime

and so on
*/
~~~~

## Exercise 10: Analyzing prefix and postfix notation (10 points)

Determine what the following code prints.
Start by reading and analyzing the code and writing down what you think the code will print.
Then create a small program to test whether you are correct.

~~~
int k = 3;
cout << k--;
cout << 4 * --k;
cout << 3 * k--;
cout << 7 - ++k;
~~~
