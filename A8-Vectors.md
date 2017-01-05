## Assignment Folder

Place source code files for this assignment in a folder named _vectors_ within your Cloud9 workspace. The files should be named as _ex1.cpp_ for exercise 1, _ex2.cpp_ for exercise 2, and so on.

## Exercise 1: Finding the maximum value (10 points)

Provide an implementation of the maximum function whose declaration is shown below. The only argument of the function is a vector _v_ of int. The function returns the largest int that is in the vector _v_.  Write test code that thoroughly tests the function. The test code should use assertions.
~~~
int maximum(const vector<int> & v)
~~~

## Exercise 2: Appending vectors (10 points)

Provide an implementation of the _appendVector_ function whose declaration is shown below. Both arguments of the function are vectors of int. The function should modify vector _v_ by appending to it all the elements of _w_. For example, if _v_ = (4, 2, 5) and _w_ = (11, 3), then _v_ will become (4, 2, 5, 11, 3) as a result of calling the function. Hint: the vector class has a function called _push_back_ that appends values passed into it.

~~~
void appendVector(vector<int> & v, const vector<int> & w);
~~~

Write test code that thoroughly tests the function. The test code should use assertions.

## Exercise 3: Probability of a prime number (10 points)

~~~
int countPrimes(const vector<Number> & v);
~~~

Write a function named countPrimes that takes a vector of Number class instances and returns the number of prime numbers in the the vector. Use the Number class you defined in the [[A7 Classes]] assignment. The declaration of countPrimes is given above.

Note: For your code to compile, the _isPrime_ function of your Number class should be declared _const_.

Use the following code for your main function.

~~~
#include <iostream>
#include <vector>
#include <cmath>
#include <cstdlib>
#include <ctime>

int main() {
        srand(time(0));
        const int N = 1000;
        vector<Number> v;
        for (int i = 0; i < N; ++i) {
                int r;
                do { r = rand(); } while (r < 2); // Make sure r is not 0 or 1.
                v.push_back(Number(r));
        }
        cout    << "The percentage of primes in [2, " << INT_MAX << "] is "
                << countPrimes(v) / (double) N 
                << endl;
}
~~~

## Exercise 4: Prime factors (10 points)

Implement a function that takes an integer as its sole argument and returns a vector containing the prime factors of that number.  For example, if you pass in 100, then function returns the vector _(2, 2, 5, 5)_.  The function signature should look like the following.

~~~
vector<int> factor(int n)
~~~

Write test code that thoroughly tests the function. The test code should use assertions.

Note: You solved a similar problem in the [[A4 Loops]] assignment.  

## Submit Your Work

Submit your work by sending the url of your Cloud9 workspace to the teaching assistant.  The subject line of your email should be _201 Assignment: Vectors_.

## Example quiz questions

1) Any of the above problems may appear on a quiz.

2) Any of the problems from [[A5 Arrays]] formulated with vectors may appear on a quiz.

3) Any of the problems from [[A6 Searching and Sorting]] formulated with vectors may appear on a quiz.

4) Implement a function that replaces in a vector each occurrence of the number 0 with the
number 1 and the number 13 with the number 7 and leaves all other values unchanged. For
example, the function would convert (13, 1, 0, 26, 7) to (7, 1, 1, 26, 7). A declaration of the
function is as follows.

~~~
void cleanse(vector<int> & v)
~~~

5) Appending vectors

Provide an implementation of the appendVector function whose declaration is shown below. Both arguments of the function are vectors of int. The function should modify vector _v_ by appending to it all the elements of _w_. For example, if _v_ = (4, 2, 5) and _w_ = (11, 3), then v will become (4, 2, 5, 11, 3) as a result of calling the function. Hint: the vector class has a function called push_back that appends values passed into it.

~~~
void appendVector(vector<int> & v, const vector<int> & w)
~~~

6) Write test code that tests the function you implemented in the previous problem. The test code should use assertions.

7) Vector insertion

Suppose a vector _v_ contains a sequence of integers ordered from lowest to highest. For example, _v_ might contain the values 3, 6, 7, 12. Write a function called insert that takes this vector _v_ as a first argument and an integer _k_ as the second argument. The function inserts _k_ into the vector so that it preserves the order of elements. For example, if _v_ were (3, 6, 7, 12) and _k_ were 5, then after calling the function, _v_ would be (3, 5, 6, 7, 12). In your implementation of insert, do not use the insert function of the vector class (v.insert).

8) Write test code that tests the function you implemented in the previous problem. The test code should use assertions.

9) Counting occurrences

Implement the function countOccurrences whose declaration appears below. The first argument of the function is a vector _v_ of integers and the second argument is an integer _k_. The function returns the number of times _k_ occurs in _v_.

~~~
int countOccurrences(const vector<int> & v, int k)
~~~

10) Identical Vectors 

Write a function that checks whether two vectors are identical (contain exactly the same elements in the same order). A declaration of the function is shown below. The function returns true if the two vectors are identical; otherwise it returns false.

~~~
bool areIdentical(const vector<int> & a, const vector<int> & b)
~~~

11) Unlucky Vectors

Implement a function that determines if the unlucky number 13 appears in a vector. The function returns true if 13 appears in the vector at least once; otherwise it returns false.  A declaration of the function is as follows.

~~~
bool isUnlucky(vector<int> & v)
~~~

12) Ordered Vectors

Write a function called isStrictlyIncreasing that checks whether a vector of integers contains values that are in strictly increasing order. A declaration of the function is shown below. The function returns true if the elements are in strictly increasing order; otherwise it returns false. For example, it will return true for (-2, 4, 5, 6, 8) and it will return false for (3, 4, 6, 6, 9).

~~~
bool isStrictlyIncreasing(const vector<int> & v)
~~~

13) Revealing logic errors

The function maxValue given below is supposed to return the largest value that appears in a vector; however, there is a logic error in the code. Write test code that exposes the error.  Your test code should use the assert function to terminate the program.
~~~
int maxValue(vector<int> & v) {
    int largest = 0;
    for (int i = 0; i < len, ++i) {
        If (v[i] > largest) largest = v[i];
    }
    return largest;
}
~~~

<!--
## Answers to example quiz questions

4) 
~~~
for (int i = 0; i < v.size(); ++i) {
    if (v[i] == 0) v[i] = 1;
    if (v[i] == 13) v[i] = 7;
}    
~~~

5) 
~~~
for (int i = 0; i < w.size(); ++i) {
    v.push_back(w[i]);
}
~~~

6) 
~~~
vector<int> a;
vector<int> b;
a.push_back(1);
b.push_back(2);
b.push_back(3);
append(a, b);
assert(a.size() == 3);
assert(a[0] == 1);
assert(a[1] == 2);
assert(a[2] == 3);
~~~

7) 
~~~
v.push_back(k);
for (int i = v.size() - 1; i > 0; --i) {
    if (v[i - 1] > v[i]) return;
    swap(v[i - 1], v[i]);
}
~~~

8) 
~~~
vector<int> v;
v.push_back(1);
v.push_back(4);
v.push_back(9);
insert(v, 3);
assert(v.size() == 4);
assert(v[0] == 1);
assert(v[1] == 3);
assert(v[2] == 4);
assert(v[3] == 9);
~~~

9) 
~~~
int count = 0;
for (int i = 0; i < v.size(); ++i) {
    if (v[i] == k) ++count;
}
return count;
~~~

10) 
~~~
for (int i = 0; i < a.size(); ++i) {
    if (a.size() != b.size()) return false;
}
return true;
~~~

11) 
~~~
for (int i = 0; i < v.size(); ++i) {
    if (v[i] == 13) return true;
}
return false;
~~~

12) 
~~~
for (int i = 0; i < v.size() - 1; ++i) {
    if (v[i] >= v[i + 1]) return false;
}
return true;
~~~

13) 
~~~
vector<int> v;
v.push_back(-1);
assert(maxValue(v) == -1);
~~~
-->
