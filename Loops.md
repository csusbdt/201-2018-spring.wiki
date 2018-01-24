## Loops

* while loop
* do while loop
* for loop
* continue statements
* break statements inside loops

The following program prints "Hello" vertically in the console window.
It is an example of a range-based _for_ loop.

~~~
#include <iostream>

using namespace std;

int main() {
    string s = "Hello";
    for (char c : s) {
        cout << c << endl;
    }
    return 0;
}
~~~

Here is a program with the same behavior as the previous one but written with a traditional _for_ loop.
~~~
int main() {
    string s = "Hello";
    for (int i = 0; i < s.size(); ++i) {
        cout << s[i] << endl;
    }
    return 0;
}
~~~

Here is a program with the same behavior as the previous but written with a _while_ loop.
~~~
int main() {
    string s = "Hello";
    int i = 0;
    while (i < s.size()) {
        cout << s[i] << endl;
        ++i;
    }
    return 0;
}
~~~

Here is a program with the same behavior as the previous but written with a do-while loop.
~~~
int main() {
    string s = "Hello";
    int i = 0;
    do {
        cout << s[i] << endl;
        ++i;
    } while (i < s.size());
    return 0;
}
~~~

A loop written as a _while_ loop and always be rewritten using a _for_ loop and vice versa.

## Additional Reading

[Statements and Flow Control](http://www.cplusplus.com/doc/tutorial/control/)

## Optional Videos

* [Lecture 6](https://youtu.be/AIK4E0tQgDo?t=12m47s) start at 12m47s
* [Lecture 7b](https://youtu.be/Vnig5VdORFA)
* [Lecture 8a](https://youtu.be/G3JoS7iaj68)
* [Lecture 9b](https://youtu.be/auTa7XgDmAI)
