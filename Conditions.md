## Data input and output

~~~
cout << "What is the temperature? ";
int temperature;
cin >> temperature;
~~~

## _If_ statement

* If statement would be evaluated, if the conditional expression is true

~~~
if (temperature <= 32) {
    A << endl;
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
    cout << "Water will freeze." << endl;    //cout is an output stream. the expression cout << ____ evaluates to cout 


// sample. these are equalient 
cout << " Water will freeze.";
cout << endl;
 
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
## Precedence & Associativity Summary

Operators | Associativity | Precedence Order 
:-:|:-:|:-:|:-------------:
!         | -             | Highest                      
*,/,%     | left to right | &#8595;                       
+,-       | left to right | &#8595;                       
<,<=,>,>= | left to right | &#8595;                       
==, !=    | left to right | &#8595;                       
&&        | left to right | &#8595;                       
&#124;&#124; | left to right | &#8595;                        
=, +=, –=, *=, /=, %= | right to left | Lowest

## Boolean operators

* The symbol __&amp;&amp;__ means "and".
* The expression (__a &amp;&amp; b__) is __true__ if both operands __a__ and __b__ are __true__. Otherwise, it's __false__. 

 a | b | a &amp;&amp; b
:-:|:-:|:-------------:
 T | T | T
 T | F | F
 F | T | F
 F | F | F

* The symbol __&#124;&#124;__ means "or".
* The expression a &#124;&#124; b is __true__ if at least one of the __operands__ is __true__. Otherwise, its __false__.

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

