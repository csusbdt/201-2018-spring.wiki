## Notes

* [[Classes]]

## Exercise 1: Finding the maximum value (10 points)

Provide an implementation of the maximum function whose declaration is shown below. The only argument of the function is a vector _v_ of int. The function returns the largest int that is in the vector _v_.
~~~
int maximum(const vector<int> & v)
~~~

## Exercise 2: Appending vectors (10 points)

Provide an implementation of the _appendVector_ function whose declaration is shown below. Both arguments of the function are vectors of int. The function should modify vector _v_ by appending to it all the elements of _w_. For example, if _v_ = (4, 2, 5) and _w_ = (11, 3), then _v_ will become (4, 2, 5, 11, 3) as a result of calling the function. Hint: the vector class has a function called _push_back_ that appends values passed into it.

~~~
void appendVector(vector<int> & v, const vector<int> & w);
~~~

## Exercise 3: Prime factors (10 points)

Implement a function that takes an integer as its sole argument and returns a vector containing the prime factors of that number.  For example, if you pass in 100, then function returns the vector _(2, 2, 5, 5)_.  The function signature should look like the following.

~~~
vector<int> factor(int n)
~~~

## Exercise 4: Vector insertion (10 points)

Suppose a vector _v_ contains a sequence of integers ordered from lowest to highest. For example, _v_ might contain the values 3, 6, 7, 12. Write a function called insert that takes this vector _v_ as a first argument and an integer _k_ as the second argument. The function inserts _k_ into the vector so that it preserves the order of elements. For example, if _v_ were (3, 6, 7, 12) and _k_ were 5, then after calling the function, _v_ would be (3, 5, 6, 7, 12). In your implementation of insert, do not use the insert function of the vector class (v.insert).
