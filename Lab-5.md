## Notes

* [[Arrays]] and [[Vectors]]
* [[Searching]]
* [[Sorting]]

## Exercise 1: Debugging logic errors

The function minValue given below is supposed to return the smallest value that appears in a vector; however, there is a logic error in the code. Fix it.

~~~
int minValue(const vector<int> & v) {
    int smallest = 0;
    for (int i = 0; i < v.size(); ++i) {
        if (a[i] < smallest) smallest = a[i];
    }
    return smallest;
}
~~~

Hint: the function fails for some vectors; try to come up with an array that causes the function to fail
(returns a value that is not the minimum).


## Exercise 2: Max value in a vector

Provide an implementation of the _maximum_ function whose declaration is shown below. The function returns the largest int that is in the vector passed into the function.
~~~
int maximum(const vector<int> & v)
~~~


## Exercise 3: Counting occurrences

Implement the function _countOccurrences_ whose declaration appears below. The first argument of the function is a vector v of integers, the second argument is an integer _k_. The function returns the number of times _k_ occurs in _v_.

~~~
int countOccurrences(const vector<int> & v, int k)
~~~


## Exercise 4: Lucky vectors

Implement a function that determines if a vector of int is lucky. The function returns true if the vector passed into it contains at least one 7 and no 13's; otherwise it returns false. A declaration of the function is shown below.
~~~
bool isLucky(const vector<int> & v)
~~~

## Exercise 5: Strictly increasing vectors

Write a function called _isStrictlyIncreasing_ that checks whether a vector of integers contains values that are in strictly increasing order. A declaration of the function is shown below. The function returns true if the elements are in strictly increasing order; otherwise it returns false. For example, it will return true for (-2, 4, 5, 6, 8) and it will return false for (3, 4, 6, 6, 9).

~~~
bool isStrictlyIncreasing(const vector<int> & v)
~~~

##  Extra Credit: The _which_ command

Implement a version of the _which_ command.  This will be a time consuming project if you do it right.
By doing it right I mean solve the problem without searching the internet for code that implements the __which__ command.
No extra credit is available for locating someone else's code.

The _which_ command displays the pathname of an executable.
See [[Command Line]] for additional context.

You can accomplish this task using the following procedure.

1. Parse the environmental variable __PATH__ into tokens delimited by colons.
   These tokens will be absolute pathnames to folders containing executable files.
1. For each token, generate a list of filenames in the folder it identifies.
1. For each filename, check to see if it is equal to argv[1].
   If there is a match, print out the pathname to the folder followed by the filename.

You also can use the following program as a starting point for solving this problem.
This starter code demonstrates how to run the _echo_ command and capture its output.

~~~
#include <iostream>
#include <fstream>
#include <cerrno>
#include <cstring>

using namespace std;

int main(int argc, char * argv[]) {
        const char * cmd = "echo $PATH";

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

Hint: You can run the echo command with `$PATH` shown above to get a list of directories where Bash searches to find the executable files for commands entered on the command line.  Use a similar process to list the contents of each of these directories.  Check to see if the command in `arg[1]` appears in any of these lists.  The [__find_last_of__ function of the string class](http://www.cplusplus.com/reference/string/string/find_last_of/) might be useful.
