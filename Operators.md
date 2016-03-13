## Reading

* [Operators](http://www.cplusplus.com/doc/tutorial/operators/)

## Assignment operator

~~~
int k;
k = 10;

int n;
n = k;

cout << 5 + (n = 6) << endl; // Prints 11 and n gets set to 6.

int m;
m = n = k = 13;  // They're all set to 13.
~~~

## Arithmetic operators

* basic arithmetic operators
* compound assignment operators
* increment operators

## Boolean operators

* relational and comparison <, >, ==, !=, <=, => 
* common bug is to confuse assignment with equality
* logical operators &&, ||, !

 a | b | a &amp;&amp; b
:-:|:-:|:-------------:
 T | T | T
 T | F | F
 F | T | F
 F | F | F

 a | b | a &x124;&x124; b
:-:|:-:|:---------------:
 T | T | T
 T | F | T
 F | T | T
 F | F | F

 a | !a 
:-:|:--:
 T | F
 F | T
