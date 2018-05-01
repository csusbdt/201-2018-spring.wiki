## Notes

* [[Vectors]]

## Exercise 1: Comparing vectors

Write a function that checks whether two vectors are identical (contain exactly the same elements in the same order). A declaration of the function is shown below. The function returns true if the two arrays are identical; otherwise it returns false.
~~~
bool areIdentical(const vector<int> & u, const vector<int> & v)
~~~

## Exercise 2: Linear Search

~~~
int search(const vector<int> & v, int k);
~~~

Implement a function that searches for a given value k in a vector of integers. Do not assume the values are in order. If the value is found, the function returns the index of the value in the vector; otherwise it returns -1. For example, for v = (-2, 4, 18, 6, -10) and k = 1, the function returns -1. and for k = 4 it returns 1. A declaration of the function is given above. Include test code.

## Exercise 3: Binary search (10 points)

~~~
int binarySearch(const vector<int> & v, int k);
~~~

Implement a function that uses binary search to find a given value _k_ in a vector of integers _v_ whose elements are in increasing order. If the value is found, the function returns the index of the value in the array; otherwise it returns -1. For example, for _v_ = (-2, 4, 5, 6, 8) and _k_ = 1, the function returns -1. For _k_ = 5 it returns 2. A declaration of the function is given above. Write your own implementation of binary search; do not use the search function available in the C++ standard library.

Write test code that thoroughly tests your function.

## Exercise 4: Sorting (10 points)

~~~
void mysort(const vector<int> & v)
~~~

Write a function called mysort that rearranges elements of a vector _v_ so that they form an increasing sequence of values. Allow for different array positions to contain the same value.

Develop your own sorting algorithm; do not use a predefined sort routine from the standard library.

Implement a simple sorting algorithm rather than an efficient algorithm.

Write code that thoroughly tests your function.

## Exercise 5: Comparison (10 points)

For this exercise, create 2 programs defined in files _slow.cpp_ and _fast.cpp_.

In slow.cpp, generate a random array of size 200,000 and pass it to your sorting algorithm. Run the program and observe that it never ends. Press CTRL C to terminate the process.

In fast.cpp, generate a random array of size 200,000 and pass it to the sort routine that is part of the C++ standard library. The following code shows how you would call the sort function on an array _a_ of size 200,000.

~~~
sort(v.begin(), v.end());
~~~

If the above line fails to compile, you may need to include the algorithm header as follows.

~~~
#include <algorithm>
~~~

Run fast.cpp and notice how quickly it terminates. The reason for this is that the sorting function in the standard library is using is more efficient than the one you produced. How quickly algorithms terminate is within an area of computer science referred to as complexity theory.
