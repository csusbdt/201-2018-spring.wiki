When the name of a variable or function is defined in a program,
the places where that name is visible is referred to as the _scope_ of the name.
For example, consider the following program.

~~~
// The following code does not compile.

int main() {
   int k = 3;
   cout << addOne(k); // prints 4
}

int addOne(int i) { 
   return i + 1; 
}
~~~

The above code will not compile because the function _addOne_ is defined after the main function
and so it is no visible to the main function.  You can fix this problem in one of 2 ways.
In the first way, you move the function so that it precedes the main function,
which is shown in the following.

~~~
// The following code compiles.

int addOne(int i) { 
   return i + 1; 
}

int main() {
   int k = 3;
   cout << addOne(k); // prints 4
}
~~~

In the second way, you use a _forward declaration_ to declare the existence of the function
and information needed to call it (name, return type, parameters).  The definition of the function
can then be done after code that calls it.  The following code illustrates this.

~~~
// The following code compiles.
int addOne(int i);

int main() {
   int k = 3;
   cout << addOne(k); // prints 4
}

int addOne(int i) { 
   return i + 1; 
}
~~~

So a name is visible after it has been declared.

Another role that is a part of scope is that a name is not visible outside of the code block in which it is defined.
For example, the following code does not compile because `k` is visible only inside the code block comprising the main function.

~~~
// The following code does not compile.
int addOne();

int main() {
   int k = 3;
   cout << addOne();
}

int addOne() { 
   return k + 1; // k is not visible here.
}
~~~

In general, a name is not visible outside of the code block in which it is declared.
However, names are visible to code inside nested code blocks that are within the name's codeblock.
For example, the following code compiles.

~~~
// The following code compiles.
int main() {
   int k = 3;
   for (int i = 0; i < 3; ++i) {
      cout << k + i;
   }
}
~~~

However, variables defined inside code blocks are not visible to code that sits above the code block.
The following code fails to compile.

~~~
// The following code does not compile.
int main() {
   if (rand() < .5) {
      int k = 3;
   }
   cout << k;   // k is not visible here.
}
~~~
