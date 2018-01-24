## Linear search

When the items in an array are not in order, finding a particular value needs to be with linear search.  This means, each item needs to be examined one after another until you either find the value you are looking for of determine that the value is not present.  

For example, suppose the array where `a = [3, 9, 2, 11, -2]`.  If we were given a value _k_ to find in _a_, we would compare _k_ with 3, then 9, then 11, then -2.  If _k_ where equal to 9, then the search would stop after the second comparison.  If _k_ were 12, then the search would require 5 comparisons to determine that _k_ is not in _a_.  So in the worst case scenario, if there are _n_ values in the array, then it would take _n_ comparisons to determine that k is not in _a_.  As the size of the array increases, the amount of work needed to locate _k_ in _a_ in the worst case increases proportionately.

The following is a function that finds an integer _k_ in an array _a_ containing _n_ integers.

~~~
int linearSearch(int a[], int n, int k) {
   for (int i = 0; i < n; ++i) {
      if (a[i] == k) return i;
   }
   return -1;
}
~~~

When _k_ is in _a_, the function _linearSearch_ returns the position of _k_ in _a_.  When _k_ is not in _a_, then _linearSearch_ returns -1.  

Returning -1 to indicate that a value is not in an array is the common convention used by programmers, probably because -1 is the simplest number that is not a valid index.

## Binary search

When the items in an array are _in order_, finding a particular value can be done efficiently with a process called _binary search_.  This process resembles looking up a name in a phone book or a word in a dictionary.  One looks up a name in a phone book by successively shrinking a range of pages until you arrive at a single page with the name on it or can determine that the name is not in the book.

As an example, take the array fro the linear search example and rearrange the values so they are in increasing order.  The result is `a = [-2, 2, 3, 9, 11]`.  If we were given a value _k_ to find in _a_, we could start by comparing _k_ with the value 3 because it is in the middle of the array.  If _k_ is equal to 3, then we found _k_ in _a_ and we are done.  If _k_ is smaller than 3, then we would narrow the search to the sub-array _[-2, 2]_.  If _k_ is larger than 3, we would marrow the search to _[9, 11]_. After narrowing the search, you could apply the same process tot he sub-array.  You can imagine how this would work for a large sequence of values that are in order; you successively half the sequence until you arrive at the value.

The following is a function that finds an integer _k_ in an array _a_ containing _n_ integers.

~~~
int binarySearch(int a[], int n, int k) {
   int s = 0;
   int e = n - 1;
   while (s <= e) {
      int m = (s + e) / 2;
      if (k == a[i]) return i;
      else if (k < a[i]) e = m - 1;
      else if (k > a[i]) s = m + 1;
   }
   return -1;
}
~~~

## Optional Videos

* [Linear and binary search in C++](https://youtu.be/IYzrKnOnp58)
* [Lecture 9a](https://youtu.be/PTl3A0YmFuc)
