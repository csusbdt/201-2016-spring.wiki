# THIS ASSIGNMENT REMOVED FROM COURSE

## Learning Objectives for this Assignment

* Learn how to implement and call functions.
* Understand what is meant by the term side effect.
* Learn about reference parameters.
* Understand the concept of scope.
* Understand how to test programs, including the concepts of unit testing, boundary cases and test coverage.

## Assignment Folder

Place source code files for this assignment in a folder named _functions_ within your Cloud9 workspace. The files should be named as _ex1.cpp_ for exercise 1, _ex2.cpp_ for exercise 2, and so on.


## Exercise 4: Generating random colors (10 points)

Write a program that generates a different list of 100 random RGB color values using hexadecimal notation. The program should write something like the following into cout.

~~~
324AF3
6A3125
... 98 additional RGB values
~~~

To solve this problem you need to generate strings with 6 characters where each character is randomly chosen from the following set of symbols.

~~~
{ '0', '1', '2', '3', '4', '5', '6', '7', '8', '9', 'A', 'B', 'C', 'D', 'E', 'F' }
~~~

To make the choice random, you need to use the modulo operator (%). Specifically, use the expression rand()%16 to get a random integer between 0 and 15.

You are required to solve this problem by defining a loop within a loop. In fact, with the language features of C++ covered until this point, the solution to this problem requires a loop within a loop. If you know how to solve the problem without a nested loop, then you are required to solved it with a nested loop anyway, because learning how to write nested loops is the main learning objective of this exercise.

The program should generate a different list of color values each times it runs. To get this result, you need to seed the random number generator with a new value each time the program runs. One easy way to do this is to use the current time in seconds as a seed value. The following code shows how to do this.

~~~
#include <cstdlib>

...

main()
{
    srand(time(0));

...
~~~

## Exercise 4: Generate a web page (10 points)

Write a program that generates a web page that contains a list of 100 random RGB color values. The program should write something like the following into _cout_.

~~~
<html>
  <head>
    <title>Assignment 1 Exercise 2</title>
  </head>
  <body>
    <ol>
        <li style="color: #324AF3">324AF3</li>
        <li style="color: #6A3125">6A3125</li>

         ... 98 additional list items here ...

    </ol>
  </body>
</html>
~~~

Organize your code using functions.

The following shows how to save the output of your program to a file named colors.html. After doing this, open the file in a web browser to see the result.

~~~
./a.out > colors.html
~~~

## Submit Your Work

Submit your work by sending the url of your Cloud9 workspace to the teaching assistant and CC me.  The subject line of your email should be _201 Assignment: Functions_.
