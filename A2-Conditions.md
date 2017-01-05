## Assignment Folder

The source code files for this assignment should be placed in a folder named _conditions_ in your Cloud9 workspace.  The files should be named as _ex1.cpp_ for exercise 1, _ex2.cpp_ for exercise 2, and so on.

## Exercise 1: Practice with mathematical expressions (10 points)

Write a console program that prompts the user for 2 double precision floating point values x and y. Have the program compute and display the sine of the average of x and y.

The sine function is declared in the cmath header so you'll need to include it as follows.

~~~
#include <cmath>
~~~

## Exercise 2: The _if_ Statement (10 points)

Write a C++ program that prompts the user to enter a number between 3 and 12, inclusive. If the user enters a number inside [3, 12], the program displays "good number", otherwise the program displays "bad number".

Hint: use an _if_ statement.

## Exercise 3: Modulo operator (10 points)

Write a C++ program that prompts the user for an integer. The program reads the integer and displays "even number" if the number is even or "odd number" if the number is odd.

Hint: use the modulo operator (%)

## Exercise 4: The if-else statement (10 points)

Write a C++ program that prompts the user for a temperature value. The program should print "cool" when the temperature is greater than 40 and less than or equal to 60, should print "warm" when the temperature is greater than 60 and less than or equal to 85 and should print "don't go outside" for all other temperature values.

Hint: use an _if-else_ statement

## Exercise 5: OR operator (10 points)

Write a C++ program that prompts the user for a temperature.  If the user enters a number less than 50 or greater than 90 then print "Let's not go out today."

## Exercise 6: Random integers (10 points)

Write a program that prints a random integer.

The C++ standard library contains a pseudo random number generator that you can use to solve this problem. The function _rand_ returns a pseudo random number. To use _rand_ in your programs, you need to include the cstdlib header as follows.

~~~
#include <cstdlib>
~~~

The function _rand_ will return the same sequence of values for a given seed. You can change the sequence of values it returns by changing the seed as follows.

~~~
srand(719);  // Seed the random number generator with 719.
~~~

The following is an example of how you can use the return value of _rand_.

~~~
cout << rand();
~~~

You can vary the seed passed into _srand_ by calling the time function. Calling the time function with 0 as an argument produces the number of seconds from a given epoch (January 1, 1970 by convention). The following code shows how to seed _rand_ with this time.

~~~
srand(time(0));
~~~

You'll need to call srand with the time function in order to get a different random number each time you run the program.

## Submit Your Work

Submit your work by sending the url of your Cloud9 workspace to the teaching assistant.  The subject line of your email should be _201 Assignment: Conditions_.

## Example quiz questions

1) Any of the above problems.

2) Write code that prompts the user to enter a number between 3 and 12, inclusive. If the user enters a number inside [3, 12], the program displays "good number", otherwise the program displays "bad number".

3) Suppose that t is an integer variable. Write code that prints "cool" when t is greater than 40
and less than or equal to 60, and prints "warm" when t is greater than 60 and less than or equal to 85. For all other values for t, print "don't go outside".

4) When the following code runs, what does it print?

~~~
int n = -1;
int k = n++ * -3;
cout << ++n * 4 + k;
~~~

5) When the following code runs, what does it print?

~~~
cout << 1 / 3 + 1 / 3.0;
~~~

6) Write a C++ program that prints a random number between 75 and 125.

Hint: compute 75 plus random number in [0, 50]

7) Write a C++ program that prompts the user for a temperature.  If the user enters a number less than 50 or greater than 90 then print "Let's not go out today."

<!--
## Answers to example quiz questions

2)

Alternative A:
~~~
cout << "Enter a number in [3, 12]: ";
int i;
cin >> i;
if (i >= 3 &amp;&amp; i <= 12) {
   cout << "good number" << endl;
} else {
   cout << "bad number" << endl;
}
~~~
Alternative B:
~~~
cout << "Enter a number in [3, 12]: ";
double x;
cin >> x;
if (x < 3.0 || x > 12) {
   cout << "bad number" << endl;
} else {
   cout << "good number" << endl;
}
~~~

3)
~~~
if (t > 40 &amp;&amp; t <= 60) {
   cout << "cool" << endl;
} else if (t > 60 &amp;&amp; t <= 85) {
   cout << "warm" << endl;
} else {
   cout << "don't go outside" << endl;
}
~~~

4) 7

5) .33333

6) 
~~~
int r = rand() % 51;
cout << r + 75 << endl;
~~~

7) 
~~~
cout << "temperature: " << endl;
double t;
cin >> t;
if (t < 50 || t > 90) {
    cout << "Let's not go out today." << endl;
}
~~~
-->
