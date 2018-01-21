## Data input and output

~~~
cout << "What is the temperature? ";
int temperature;
cin >> temperature;
~~~

## _If_ statement

~~~
if (temperature <= 32) {
    cout << "Water will freeze." << endl;
}

if (temperature > 32) {
    cout << "Ice will melt." << endl;
}
~~~

## _If-else_ statement

~~~
cout << "What is the temperature? ";
int temperature;
cin >> temperature;

if (temperature <= 32) {
    cout << "Water will freeze." << endl;
} else {
    cout << "Ice will melt." << endl;
}
~~~


~~~
cout << "What is the temperature? ";
int temperature;
cin >> temperature;

if (temperature <= 32) {
    cout << "It's freezing." << endl;
} else if (temperature <= 60) {
    cout << "It's cool." << endl;
} else {
    cout << "It's warm." << endl;
}
~~~


## Boolean operators

The symbol __&amp;&amp;__ means "and".

 a | b | a &amp;&amp; b
:-:|:-:|:-------------:
 T | T | T
 T | F | F
 F | T | F
 F | F | F

The symbol __&#124;&#124;__ means "or".

 a | b | a &#124;&#124; b
:-:|:-:|:---------------:
 T | T | T
 T | F | T
 F | T | T
 F | F | F

The symbol __!__ means "not".

 a | !a 
:-:|:--:
 T | F
 F | T

~~~
if (temperature > 32 && temperature < 212) {
    cout << "Water will appear as a liquid on this planet.";
}
~~~

## Additional reading

* [Statements and Flow Control](http://www.cplusplus.com/doc/tutorial/control/)
