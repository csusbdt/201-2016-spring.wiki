## Learning Objectives of this Assignment

* Learn about the boolean data type.
* Learn how to use conditional expressions (forms of the if statement).
* Learn how to compare integers, floating point numbers and strings.
* Learn how to write loops and use them to solve problems.
* Learn about nested branches and nested loops.
* Learn how to define test cases.
* Learn how to implement and call functions.
* Understand the concept of scope.
* Understand how to test programs, including the concepts of unit testing, boundary cases and test coverage.

## Assignment Folder

Place source code files for this assignment in a folder named _algorithms_ within your Cloud9 workspace. The files should be named as _ex1.cpp_ for exercise 1, _ex2.cpp_ for exercise 2, and so on.

## Exercise 1: Detecting prime numbers (10 points)

Write a console program that asks the user to enter an integer greater than 1. The program determines if the number entered is prime and writes a message to standard output stream stating whether the number is prime or not. For example, if the user enters 42, the program displays "42 is not prime." If the user enters 47, the program displays "47 is prime."

Develop 8 test cases and verify that your program runs correctly for them. The test cases should contain some prime numbers as well as non-prime values. Include test cases that try to break your program so that you are sure you have implemented the code correctly.

Include the 8 test cases within a multi-line comment near the top of your source code file. Make sure the comment is nicely organized and easy to read and understand.  Here is an example:

~~~
/*
   n       result
  ---    ------------
    2    prime
    3    prime
    4    not prime
...
*/
~~~

## Exercise 2: Listing prime numbers (10 points)

Write a console program that reads a positive integer entered by the user. The program computes and displays all the prime numbers between 2 and the number entered.

To solve this problem, you need to nest an inner loop within an outer loop.

Develop test cases and include them in a multi-line comment.

## Exercise 3: Factoring numbers (10 points)

Write a console program that asks the user to enter a positive integer greater than 1. The program computes the prime factors of the number and prints them. For example, if the user enters 100, the program displays 2 2 5 5.

Develop 8 test cases and verify that your program runs correctly for them. The test cases should contain some prime numbers as well as non-prime numbers. Include tests for edge cases, such as the numbers 2 (the first prime) and 4 (the first non-prime). Develop test cases that try to break your program so that you are sure your code is correct.

Include a description of your test cases in a multi-line comment near the top of your source code. Make sure the comment is nicely organized and easy to read and understand.


## Exercise 4: Detecting prime numbers with functions (10 points)

Implement a function that takes an integer value and returns true if the integer is a prime number and false otherwise. The function should have the following signature.

~~~
bool is_prime(int n)
~~~

Use an assert statement inside the function to check the precondition that n is greater than one.

Include the function in a console program that calls the is_prime function with a range of values that test several common cases as well as the boundary cases. Use an assert statement for each test case. For example, the following tests that the function returns false for the value 100.

~~~
assert(is_prime(100) == false);
~~~

You need to include the cassert header in your code in order to use the assert function.

~~~
#include <cassert>
~~~

## Exercise 5: Listing prime numbers with functions (10 points)

In Exercise 2, you wrote a console application that computes and displays all the prime numbers inclusively between 2 and a number entered by the user. Write a program that has the same inputs and outputs as this previous exercise, but this time use the is_prime function you developed in the previous problem to simplify your code. Specifically, replace the inner loop by a call to is_prime so that your new program uses a single loop inside the main function rather than a loop nested within another loop.

## <s>Exercise 6: Listing random colors with functions (10 points)</s>

<s>Re-organize the code in your solution to listing random colors problem of the previous lab so that generation of a random color string is performed in a function. Use functions to remove any nested loops (loops within loops) that are in your code.</s>

## Submit Your Work

Submit your work by sending the url of your Cloud9 workspace to the teaching assistant and CC me.  The subject line of your email should be _201 Assignment: Algorithms_.
