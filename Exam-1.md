## Sample Questions

__Figure 1:__
~~~
int i = 3;
while (i < 27) {
    cout << i + 1 << endl;
    i = i * 3;
}
~~~

1) When the code in Figure 1 runs what does it print?

__Figure 2:__
~~~
int n = -1;
int k = n++ * -3;
cout << ++n * 4 + k;
~~~

2) When the code in Figure 2 runs what does it print?

__Figure 3:__
~~~
int n = 10;
for (int i = 0; i < 40; ++i) {
    n = n + 3;
}
cout << n + 2;
~~~

3) When the code in Figure 3 runs what does it print?

__Figure 4:__
~~~
int i = 5;
while (i > 0) {
    i = i - 2;
}
cout << i;
~~~

4) When the code in Figure 4 runs what does it print?

__Figure 5:__
~~~
cout << 1 / 3 + 1 / 3.0;
~~~

5) When the code in Figure 5 runs what does it print?

__Figure 6:__
~~~
int i = 4;
for (int k = 0; k < 300; ++k) {
    i = i + 3;
}
cout << i;
~~~

6) When the code in Figure 6 runs what does it print?

7) Write code that prints 220 random integers that are greater than or equal to 0 and strictly less than 200.

8) Suppose that n is an integer greater than 1. Write code that determines whether n is prime.
The program should print "prime" when n is prime and "not prime" when n is not prime.

9) Suppose that t is an integer variable. Write code that prints "cool" when t is greater than 40
and less than or equal to 60, and prints "warm" when t is greater than 60 and less than or equal to 85. For all other values for t, print "don't go outside".

10) Show the Unix command to display your current location in the file system.

11) Show the Unix command to change the current directory to a folder named sam located in
your home directory.

12) Suppose that you have a file named main.cpp that is in a folder in your home directory.
Suppose that this folder is your current directory. Show the Unix command to copy main.cpp to
your home directory.

13) Show the Unix command to list the contents of a folder in your home directory named lab1.

14) Implement a function that takes an integer value and returns true if the integer is a prime number and false otherwise. The function should have the following signature.
~~~
bool is_prime(int n)
~~~

15) Provide an implementation of the _mymaximum_ function whose declaration is shown below. The first argument of the function is an array of int and the second argument is the number of ints that are in the array. The function returns the largest int that is in the array.
~~~
int mymaximum(int a[], int numberOfElements)
~~~

16) Implement the function _countOccurrences_ whose declaration appears below. The first argument of the function is an array a of integers, the second argument _len_ is the number of elements in the array, and the third argument is an integer k. The function returns the number of times k occurs in a.
~~~
int countOccurrences(int a[], int len, int k)
~~~

17) Implement the function _isAllZeros_ that uses a loop nested inside another loop to determine whether a 2-dimensional array contains only zeros. A declaration of the function is shown above. The array passed into the function will have 50 rows and 100 columns.
~~~
bool isAllZeros(int a[50][100])
~~~

18) Write a predicate function that checks whether two arrays are identical (contain exactly the same elements in the same order). A declaration of the function is shown below. The function returns true if the two arrays are identical; otherwise it returns false.
~~~
bool areIdentical(int a[], int b[], int len)
~~~

19) Implement a function that determines if the unlucky number 13 appears in an array. The function returns true if 13 appears in the array at least once; otherwise it returns false. A declaration of the function is shown below.
~~~
bool isUnlucky(int a[], int len)
~~~

20) Write a predicate function called isStrictlyIncreasing that checks whether an array of integers contains values that are in strictly increasing order. A declaration of the function is shown below. The function returns true if the elements are in strictly increasing order; otherwise it returns false. For example, it will return true for (-2, 4, 5, 6, 8) and it will return false for (3, 4, 6, 6, 9).
~~~
bool isStrictlyIncreasing(int a[], int len)
~~~

21) Write a program that implements Guess-the-Number game. The program should enter a loop that starts by printing "What is the number?" After printing this, it reads the user response. (Use cin >> n to read the user response.) If the user enters a value less than 1776, the program prints "too small" and continues the loop. If the user enters a number larger than 1776, the program prints "too big" and continues the loop. If the user enters the number 1776, the program prints "you got it" and then terminates.
