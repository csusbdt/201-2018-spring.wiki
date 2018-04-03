## Notes

* [[Arrays]]
* [[Searching]]
* [[Sorting]]

## Exercise 1: Debugging logic errors (10 points)

The function minValue given below is supposed to return the smallest value that appears in an array; however, there is a logic error in the code. Fix it.

~~~
int minValue(int a[], int len) {
    int smallest = 0;
    for (int i = 0; i < len; ++i) {
        if (a[i] < smallest) smallest = a[i];
    }
    return smallest;
}
~~~

Hint: the function fails for some arrays; try to come up with an array that causes the function to fail
(returns a value that is not the minimum).


## Exercise 2: Max value in an array (10 points)

Provide an implementation of the _maximum_ function whose declaration is shown below. The first argument of the function is an array of int and the second argument is the number of ints that are in the array. The function returns the largest int that is in the array.
~~~
int maximum(int a[], int numberOfElements)
~~~


## Exercise 3: Counting occurrences (10 points)

Implement the function _countOccurrences_ whose declaration appears below. The first argument of the function is an array _a_ of integers, the second argument _len_ is the number of elements in the array, and the third argument is an integer _k_. The function returns the number of times _k_ occurs in _a_.

~~~
int countOccurrences(int a[], int len, int k)
~~~


## Exercise 4: Lucky arrays (10 points)

Implement a function that determines if an array of int is lucky. The function returns true if the array passed into it contains at least one 7 and no 13's; otherwise it returns false. A declaration of the function is shown below.
~~~
bool isLucky(int a[], int len)
~~~

## Exercise 5: Two dimensional arrays (10 points)

Implement a function that counts the number of negative integers in a two-dimensional array with 100 rows and 100 columns. The function takes a two-dimensional array of int and returns the number of negative numbers in it. A declaration of the function is shown below.

~~~
int countNegatives(int a[100][100]);
~~~

## Exercise 6: Strictly increasing arrays (10 points)

Write a function called _isStrictlyIncreasing_ that checks whether an array of integers contains values that are in strictly increasing order. A declaration of the function is shown below. The function returns true if the elements are in strictly increasing order; otherwise it returns false. For example, it will return true for (-2, 4, 5, 6, 8) and it will return false for (3, 4, 6, 6, 9).

~~~
bool isStrictlyIncreasing(int a[], int len)
~~~

<!--
##  Exercise 7: The _echo_ command

Implement a version of the _echo_ command.

See [Command Line, section Command line arguments](Command-Line#command-line-arguments) for a description of the _echo_ command and the beginning of a solution.


##  Exercise 8: The _which_ command

Implement a version of the _which_ command.

The _which_ command displays the pathname of an executable.
See [[Command Line]] for additional context.

You can accomplish this task using the following procedure.

1. Parse the environmental variable __PATH__ into tokens delimited by colons.
   These tokens will be absolute pathnames to folders containing executable files.
1. For each token, generate a list of filenames in the folder it identifies.
1. For each filename, check to see if it is equal to argv[1].
   If there is a match, print out the pathname to the folder followed by the filename.

You also can use the following program as a starting point for solving this problem.
This starter code demonstrates how to run the _ls_ command and capture its output.

~~~
#include <iostream>
#include <fstream>
#include <cerrno>
#include <cstring>

using namespace std;

int main(int argc, char * argv[]) {
        const char * cmd = "ls";

        FILE * pipe = popen(cmd, "r");
        if (pipe == 0) {
                cout << "error: " << strerror(errno) << endl;
                return 1;
        }

        char c;
        while (fread(&c, 1, 1, pipe) == 1) {
                cout.put(c);
        }
        fclose(pipe);
}
~~~
-->
