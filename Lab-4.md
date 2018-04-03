## Notes

* [[Functions]]
* [[Code Styling]]
* [[Scope]]

## Exercise 1: Debugging compilation errors (10 points)

The following code does not compile.  Fix it.

~~~
#include <iostream>
#include <cstdlib>

using namespace std;

int main(int argc, char * args[]) {
        srand(time(0));
        int n = randomBetween(10, 20);
        cout << "Random number between 10 and 20: " << n << endl;
}

int randomBetween(int s, int e) {
        int range = e - s;
        int n = s + rand() % range;
        return n;
}
~~~

## Exercise 2: IsEven function (10 points)

Write and test a function named _isEven_ that takes an integer argument _n_ and returns a boolean value.  Implement the function so that it returns _true_ when _n_ is even and _false_ when _n_ is odd.

Write a program that calls the isEven function to test it.

## Exercise 3: Strings (10 points)

A person's initials is the first letter of their first name, followed by a period, followed by the first letter of their last name, followed by a period.  For example, the initials for _David Turner_ are _D.T._

Write a program that prompts the user for a first name and then prompt the user for a last name.  Have the program display the user's initials.

As part of your solution, define a function named _initials_, which takes 2 arguments: the first name and the last name.  The function returns the person's initials as a string.

Because the function arguments don't need to be changed and are complex data types, you should pass them into the function as const references.

Hint: use the _substr_ function or the index operator of the string data type.


## Exercise 4: Random integer function (10 points)

Implement a function named _randomInteger_ that takes as arguments a lower bound _a_ and an upper bound _b_ of an interval _[a, b]_.  The function computes and returns a random integer that falls inside this interval.  

Write a program that prompts the user for a lower bound and an upper bound.  After the user inputs these values, the program should call your _randomInteger_ function to get a random integer between the lower and upper bounds.  The program displays this value to the user and then terminates.


## Exercise 5: Lucky function (10 points)

Implement and test a function that determines if an integer is lucky. The function returns true if the number passed into it is divisible by 7 and not by 13; otherwise it returns false. A declaration of the function is shown below.

~~~
bool isLucky(int n)
~~~

Write a program that tests the function by prompting the user to enter an integer,
calls the lucky function with the integer entered by the user,
prints _lucky_ when the function returns true and prints _unlucky_ when the function returns false.

## Exercise 6: Pass by value (10 points)

Implement a function that returns an integer that is one greater than the integer passed into it. The function has the following signature.

~~~
int addOne(int k);
~~~


## Exercise 7: Pass by reference (10 points)

Implement a function that increases the value of an integer passed into it by 1. The function has the following signature.

~~~
void addOne(int & k);
~~~

Write test code to verify that you implemented the function correctly.  Unlike the previous exercise, you can not call the addOne function with a constant because the function's argument is a reference.
