## Notes

* [[Vectors]]

## Exercise 1: Debugging exercise (10 points)

Define a lucky array as one that contains at least one 7.
The following function was written to determine whether a given array of int is lucky.
However, it has a logic error.  Fix the code.

~~~
bool isLucky(int a[], int len) {
    for (int i = 0; i < len; ++i) {
        if (a[i] == 7) {
            return true;
        } else {
            return false;
        }
    }
}

int main(int argc, char * args[]) {
    int a[] = { 13, 0, -7, 3, 7, 9, 11, 7 }
    if (isLucky(a, 7)) {
        cout << "Array a is lucky." << endl;
    } else {
        cout << "Array a is unlucky." << endl;
    }
}
~~~


## Exercise 2: Comparing arrays (10 points)

Write a function that checks whether two arrays are identical (contain exactly the same elements in the same order). A declaration of the function is shown below. The function returns true if the two arrays are identical; otherwise it returns false.
~~~
bool areIdentical(int a[], int b[], int len)
~~~

## Exercise 3: Summing across 2D arrays (10 points)

Implement a function that computes the total sum of all values in a 2-dimensional array with 100 rows and 100 columns. The function takes a two-dimensional array of int and returns the total sum of all its values. A declaration of the function is shown below.

~~~
int total(int a[100][100])
~~~

## Exercise 4: Linear Search (10 points)

~~~
int search(int a[], int size, int k);
~~~

Implement a function that searches for a given value k in an array of integers. Do not assume the values are in order. If the value is found, the function returns the index of the value in the array; otherwise it returns -1. For example, for v = (-2, 4, 18, 6, -10) and k = 1, the function returns -1. and for k = 4 it returns 1. A declaration of the function is given above. Include test code.

## Exercise 5: Binary search (10 points)

~~~
int binarySearch(int a[], int size, int k);
~~~

Implement a function that uses binary search to find a given value _k_ in an array of integers _a_ whose elements are in increasing order. If the value is found, the function returns the index of the value in the array; otherwise it returns -1. For example, for _a_ = (-2, 4, 5, 6, 8) and _k_ = 1, the function returns -1. For _k_ = 5 it returns 2. A declaration of the function is given above. Write your own implementation of binary search; do not use the search function available in the C++ standard library.

Write test code that thoroughly tests your function.

## Exercise 6: Sorting (10 points)

~~~
void mysort(int a[], int len);
~~~

Write a function called mysort that rearranges elements of an array _a_ so that they form an increasing sequence of values. Allow for different array positions to contain the same value.

Develop your own sorting algorithm; do not use a predefined sort routine from the standard library.

Implement a simple sorting algorithm rather than an efficient algorithm.

Write code that thoroughly tests your function.

## Exercise 7: Comparison (10 points)

For this exercise, create 2 programs defined in files _slow.cpp_ and _fast.cpp_.

In slow.cpp, generate a random array of size 200,000 and pass it to your sorting algorithm. Run the program and observe that it never ends. Press CTRL C to terminate the process.

In fast.cpp, generate a random array of size 200,000 and pass it to the sort routine that is part of the C++ standard library. The following code shows how you would call the sort function on an array _a_ of size 200,000.

~~~
sort(a, a + 200000);
~~~

If the above line fails to compile, you may need to include the algorithm header as follows.

~~~
#include <algorithm>
~~~

Run fast.cpp and notice how quickly it terminates. The reason for this is that the sorting function in the standard library is using is more efficient than the one you produced. How quickly algorithms terminate is within an area of computer science referred to as complexity theory.
