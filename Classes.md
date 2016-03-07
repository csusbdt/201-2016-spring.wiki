## Learning Objectives for this Assignment

* Learn how to implement classes (user defined data types).
* Understand the concept of encapsulation (hiding internal details to make usage of a class more obvious).
* Understand how to implement and use accessor and mutator functions.
* Understand how to implement constructors.
* Understand how to overload member functions.
* Learn how to break the source code for a program into separate files (compilation units).

## Assignment Folder

Place source code files for this assignment in a folder named _classes_ within your Cloud9 workspace. The files should be named as _ex1.cpp_ for exercise 1 and ex2.cpp, _Number.cpp_, and _Number.h_ for exercise 2.

### Exercise 1: A Rectangle Class (20 points)

Provide an implementation of a Rectangle class.  The class should be useable in the following program.  Include this program in your submitted work.  The Rectangle class definition and main function should be in a single file named _ex1.cpp._

~~~
main() {
    Rectangle foo(3, 4);  // Create a rectangle with width of 3 and height of 4.
    Rectangle bar(5, 5);
    cout << "The area of rectangle foo is: " << foo.area() << endl;
    cout << "The area of rectangle bar is: " << bar.area() << endl;
}
~~~

## Exercise 2: A number class (20 points)

Develop a class called Number that represents an integer value. The class should have a constructor that takes the integer value as its only argument. The constructor should store this value in a private member variable.

Define a public member function called isPrime that takes no argument and returns a bool. If the number is a prime number, then isPrime returns true, otherwise it returns false.

Define another member function called isDivisibleBy that takes a single integer argument and returns a bool. If the integer passed into isDivisibleBy is a divisor for the number, then the function returns true, otherwise it returns false.

Test your implementation of the Number class using the following test code.

~~~
#include <iostream>
#include <cassert>
#include "Number.h"

using namespace std;

int main(int argc, char * argv[])
{
    Number nine(9);
    assert(!nine.isPrime());
    assert( nine.isDivisibleBy(1));
    assert(!nine.isDivisibleBy(2));
    assert( nine.isDivisibleBy(3));
    assert(!nine.isDivisibleBy(8));
    assert( nine.isDivisibleBy(9));

    Number seven(7);
    assert( seven.isPrime());
    assert( seven.isDivisibleBy(1));
    assert(!seven.isDivisibleBy(2));
    assert(!seven.isDivisibleBy(3));
    assert( seven.isDivisibleBy(7));

    Number seventySeven(77);
    assert(!seventySeven.isPrime());

    Number seventyThree(73);
    assert(seventyThree.isPrime());

    Number twentySeven(27);
    assert(!twentySeven.isPrime());
    assert(!twentySeven.isDivisibleBy(2));
    assert(twentySeven.isDivisibleBy(3));
    assert(twentySeven.isDivisibleBy(9));

    cout << "All tests passed.\n";
    cin.get();  // Use if debugging program in Visual Studio.
}
~~~

Your solution to this exercise should contain the following three files.

~~~
ex2.cpp     contains the test code given above
Number.h    contains the Number class declaration
Number.cpp  contains the implementation of the constructor and isPrime
~~~

Include a UML class diagram within a multi-line comment in Number.h.

### <s>Exercise 2: An Egg Carton Class (20 points)</s>

<s>Provide an implementation of the egg carton class described bellow. Develop test code that tests your implementation.</s>

~~~
+----------------------------------------------------------------+
|                                                                |
|                           EggCarton                            |
|                                                                |
+----------------------------------------------------------------+
|                                                                |
| - brownEggs : int                                              |
| - whiteEggs : int                                              |
|                                                                |
+----------------------------------------------------------------+
|                                                                |
| + EggCarton(brownEggs : int, whiteEggs : int)                  |
| + addBrownEggs(n : int) : bool                                 |
| + addWhiteEggs(n : int) : bool                                 |
| + getTotalEggs() : int                                         |
|                                                                |
+----------------------------------------------------------------+
~~~

<s>The UML class diagram for the EggCarton class is shown above. Instances of this class represent egg cartons that can hold up to 12 eggs. The class provides functions to add white and brown eggs. All of the functions that modify the number of eggs in the carton return false if the operation can not be done exactly as requested. For example, if there are 3 white eggs and 0 brown eggs, then addBrownEggs(10) returns false and the number of white eggs remains at 3 and brown eggs at 0. There is a member function called getTotalEggs, which returns the total number of white and brown eggs together. For example, if the carton has 1 brown and 2 white eggs, then getTotalEggs returns 3.</s>

## Submit Your Work

Submit your work by sending the url of your Cloud9 workspace to the teaching assistant and CC me.  The subject line of your email should be _201 Assignment: Classes_.
