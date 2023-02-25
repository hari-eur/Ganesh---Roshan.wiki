Welcome to the Ganesh---Roshan wiki!

Topic: 

How is a C program compiled? Please explain all the steps that are run in the background, when a C program is complied. 

What is variable, keyword and constant? What are the rules for declaring them? 

What is the difference between declaring a variable and defining a variable?

Define the term Scope, Visibility and Lifetime of a Variable? What are the different types of variables depending on variable scope?

Write a sample code for variable, keyword and constant and run it in git. 

Explain all the operators with sample code respectively. 

Output of below C sample code: 

// Working of arithmetic operators
#include <stdio.h>
int main()
{

    int a = 9,b = 4, c;
    c = a+b;
    printf("a+b = %d \n",c);
    c = a-b;
    printf("a-b = %d \n",c);
    c = a*b;
    printf("a*b = %d \n",c);
    c = a/b;
    printf("a/b = %d \n",c);
    c = a%b;
    printf("Remainder when a divided by b = %d \n",c);

    return 0;
}

Output: <br/><br/>
a+b = 13 <br/>
a-b = 5 <br/>
a*b = 36 <br/>
a/b = 2 <br/>
Remainder when a divided by b = 1 <br/>

***

// Working of increment and decrement operators
#include <stdio.h>
int main()
{

    int a = 10, b = 100;
    float c = 10.5, d = 100.5;
    printf("++a = %d \n", ++a);
    printf("--b = %d \n", --b);
    printf("++c = %f \n", ++c);
    printf("--d = %f \n", --d);

    return 0;
}

Output: <br/><br/>
++a = 11 <br/>
--b = 99 <br/>
++c = 11.5 <br/>
--d = 99.5 <br/>

***

// Working of assignment operators
#include <stdio.h>
int main()
{
    int a = 5, c;

    c = a;      // c is 5
    printf("c = %d\n", c);
    c += a;     // c is 10 
    printf("c = %d\n", c);
    c -= a;     // c is 5
    printf("c = %d\n", c);
    c *= a;     // c is 25
    printf("c = %d\n", c);
    c /= a;     // c is 5
    printf("c = %d\n", c);
    c %= a;     // c = 0
    printf("c = %d\n", c);

    return 0;
}

Output: <br/><br/>
c = 5 <br/>
c = 10 <br/>
c = 5 <br/>
c = 25 <br/>
c = 5 <br/>
c = 0 <br/>

***

// Working of relational operators
#include <stdio.h>
int main()
{
    int a = 5, b = 5, c = 10;

    printf("%d == %d is %d \n", a, b, a == b);
    printf("%d == %d is %d \n", a, c, a == c);
    printf("%d > %d is %d \n", a, b, a > b);
    printf("%d > %d is %d \n", a, c, a > c);
    printf("%d < %d is %d \n", a, b, a < b);
    printf("%d < %d is %d \n", a, c, a < c);
    printf("%d != %d is %d \n", a, b, a != b);
    printf("%d != %d is %d \n", a, c, a != c);
    printf("%d >= %d is %d \n", a, b, a >= b);
    printf("%d >= %d is %d \n", a, c, a >= c);
    printf("%d <= %d is %d \n", a, b, a <= b);
    printf("%d <= %d is %d \n", a, c, a <= c);

    return 0;
}

Output: <br/><br/>
5 == 5 is 1 <br/>
5 == 10 is 0 <br/>
5 > 5 is 0 <br/>
5 > 10 is 0 <br/>
5 < 5 is 0 <br/>
5 < 10 is 1 <br/>
5 != 5 is 0 <br/>
5 != 10 is 1 <br/>
5 >= 5 is 1 <br/>
5 >= 10 is 0 <br/>
5 <= 5 is 1 <br/>
5 <= 10 is 1 <br/>

***

#include <stdio.h>
int main()
{
    int a = 5, b = 5, c = 10, result;

    result = (a == b) && (c > b);
    printf("(a == b) && (c > b) is %d \n", result);

    result = (a == b) && (c < b);
    printf("(a == b) && (c < b) is %d \n", result);

    result = (a == b) || (c < b);
    printf("(a == b) || (c < b) is %d \n", result);

    result = (a != b) || (c < b);
    printf("(a != b) || (c < b) is %d \n", result);

    result = !(a != b);
    printf("!(a != b) is %d \n", result);

    result = !(a == b);
    printf("!(a == b) is %d \n", result);

    return 0;
}

Output: <br/><br/>
(a == b) && (c > b) is 1 <br/>
(a == b) && (c < b) is 0 <br/>
(a == b) || (c < b) is 1 <br/>
(a != b) || (c < b) is 0 <br/>
!(a != b) is 1 <br/>
!(a == b) is 0 <br/>
