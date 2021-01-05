# Basic Maths for Competitive Programming

## GCD and LCM

The GCD (Greatest Common Divisor) of two numbers is defined as the largest integer that divides both the numbers. For example, 2 is the GCD of 4 and 6. From this concept, follows something called co-primes. Two numbers are said to be co-prime if their GCD is 1. For example, 9 and 8 are co-primes because their GCD is 1.

LCM (Least Common Multiple) is defined as the smallest integer that is divisible by both the numbers. For example, 10 is the LCM of 2 and 5.

### Euclid's Algorithm

Consider two numbers a and b. The procedure of Euclid's algorithm can be broken down into a sequence of equations,

a = q<sub>0</sub>b + r<sub>0</sub>  
b = q<sub>1</sub>r<sub>0</sub> + r<sub>1</sub>   
r<sub>0</sub> = q<sub>2</sub>r<sub>1</sub> + r<sub>2</sub>   
r<sub>1</sub> = q<sub>3</sub>r<sub>2</sub> + r<sub>3</sub>   
...  

If a is smaller than b, the first step of the algorithm swaps the numbers. For example, if a < b, the initial quotient is zero and the remainder is a. Thus, r<sub>k</sub> is smaller than it's predecessor r<sub>k-1</sub>.

Since the remainders decrease with every iteration, a remainder r<sub>N</sub> must eventually equal 0, at which point this algorithm stops. The final non-zero remainder r<sub>N-1</sub> is the greatest common divisor for a and b.  

g = gcd(a, b) = gcd(b, r<sub>0</sub>) = gcd(r<sub>0</sub>, r<sub>1</sub>) = … = gcd(r<sub>N-2</sub>, r<sub>N-1</sub>) = r<sub>N-1</sub>.

For proof of the algorithm, visit [here](https://www.whitman.edu/mathematics/higher_math_online/section03.03.html).

A simple implementation of Euclid's GCD algorithm in C++ would be,   

```C++
int gcd(int a,int b)
{
    return b==0?a:gcd(b,a%b);
}
```   

Once we calculate the GCD of two numbers, we can calculate the LCM very easily.

```C++
int lcm(int a,int b)
{
    return (a*b)/gcd(a,b);
}
```

## Combinatronics

Combinatorics is the branch of mathematics that deals with combinations of elements belonging to a finite set in accordance with some constraints.

**Principle of Addition**  
The principle of addition states if a one task can be one done in m ways and another task which is mutually exclusive of the first task can be done in n ways, then the the number of possible ways in which either can be done is m+n.

**Principle of Multiplication**   
The principle of multiplication states that if one task can be done in m ways and another task which is independent of the first task can be done in n ways, after the first task has been performed, then the number of possible ways in which both the tasks can be done is m×n.

**Combinations of Objects**  
Number of ways in which you can select n objects taken r at a time. (Order does not matter.)

<sup>n</sup>C<sub>r</sub> = n! / ( r! (n - r)! )   

**Permutations of Objects**  
Number of ways you can order n objects taken r at a time. (Order matters.)

<sup>n</sup>P<sub>r</sub> = n! / (n - r)!

## Stars and Bars   

**Theorem one**

For any pair of positive integers n and k, the number of k-tuples of positive integers whose sum is n is equal to the number of (k − 1)-element subsets of a set with n − 1 elements.

Let us say that we need to distribute 7 cookies to 4 kids such that they all have at least 1. We can represent it as stars and bars.

                                			* * * | * | * | * *

Here the 4 kids get 3, 1, 1 and 2 cookies respectively. we can say that we can place (k-1) bars between (n-1) spaces between the stars. Thus, the answer is <sup>6</sup>C<sup>3</sub>.

This can be generalized as <sup>(n-1)</sup>C<sub>(k-1)</sub>.

**Theorem two**

For any pair of positive integers n and k, the number of k-tuples of non-negative integers whose sum is n is equal to the number of multisets of cardinality k − 1 taken from a set of size n + 1.

Let us say that we need to distribute 7 cookies among 4 kids where each kid may get none or more cookies. We can represent this situation using stars and bars as well.

			                         	* * * | | * * | * *

Here the 4 kids get 3, 0, 2 and 2 cookies respectively. So there are 10 symbols out of which 3 have to be bars. Thus, the answer is <sup>10</sup>C<sub>3</sub>.

This can be generalized as <sup>(n+k-1)</sup>C<sub>(k-1)</sub>.

**Properties of Combinations**

![formulae](https://camo.githubusercontent.com/d2b13c8dcb5240e99277607fd6c707ca13a68fed6a6c01f34f9e791d956c7fcd/68747470733a2f2f7777772e7374756479706167652e696e2f696d616765732f6d617468732f616c67656272612f636f6d62696e6174696f6e2d70726f706572746965732e6a7067)

## Bit Manipulation

Working on bytes, or data types comprising of bytes like ints, floats, doubles or even data structures which stores a large number of bytes is normal for a programmer. In some cases, a programmer needs to go beyond this - that is to say that in a deeper level where the importance of bits is realized.

Operations with bits are used in Data compression (data is compressed by converting it from one representation to another, to reduce the space), Exclusive-Or Encryption (an algorithm to encrypt the data for safety issues). In order to encode, decode or compress files we have to extract the data at the bit level. Bitwise Operations are faster and closer to the system and sometimes optimize the program to a good level.

We all know that 1 byte comprises of 8 bits and an integer or character can be represented using bits in computers, which we call its binary form(contains only 1 or 0) or in its base 2 form.

Example:
1) 14 = {1110}   
= 1 * 2<sup>3</sup> + 1 * 2<sup>2</sup> + 1 * 2<sup>1</sup> + 0 * 2<sup>0</sup>    
= 14.

2) 20 = {10100}  
= 1 * 2<sup>4</sup> + 0 * 2<sup>3</sup> + 1 * 2<sup>2</sup> + 0 * 2<sup>1</sup> + 0 * 2<sup>0</sup>  
= 20.
     
For characters, we use ASCII representation, which is in the form of integers which again can be represented using bits as explained above.

### Signed and Unsigned

Signed numbers can represent both positive and negative numbers. The datatype int is signed. For n bit binary number, 1 bit is reserved for sign symbol. If the value of sign bit is 0, then the given number will be positive, else if the value of sign bit is 1, then the given number will be negative. The rest of the n-1 digits represent magnitude of the number. The sign bit is the most significant bit, and has value -2<sup>n-1</sup>.    
Example:   
-7 = {1001}  
= 1*(-2<sup>3</sup>) + 0*2<sup>2</sup> + 0*2<sup>1</sup> + 1*2<sup>0</sup>  
= -7

Unsigned numbers represent positive values only. The representation is just like normal binary representation. 

### Bitwise Operators

There are different bitwise operations used in bit manipulation. These bitwise operations operate on the individual bits of the bit patterns. Bit operations are fast and can be used in optimizing time complexity. Some common bitwise operators are:

**NOT ( ~ )**: Bitwise NOT is a unary operator that flips the bits of the number i.e., if the ith bit is 0, it will change it to 1 and vice versa. Bitwise NOT is nothing but simply the one’s complement of a number. Let's take an example.

N = 5 = (0101)<sub>2</sub> ~N = ~5 = ~(0101)<sub>2</sub> = (1010)<sub>2</sub> = -6      (signed representation)   
N = 5 = (0000000000000101)<sub>2</sub> ~N = (1111111111111010)<sub>2</sub> = 65530      (unsigned, 16 bit representation)

**AND ( & )**: Bitwise AND is a binary operator that operates on two equal-length bit patterns. If both bits in the compared position of the bit patterns are 1, the bit in the resulting bit pattern is 1, otherwise 0.
 
A = 5 = (101)<sub>2</sub> , B = 3 = (011)<sub>2</sub> A & B = (101)<sub>2</sub> & (011)<sub>2</sub> = (001)<sub>2</sub> = 1  

**OR ( | )**: Bitwise OR is also a binary operator that operates on two equal-length bit patterns, similar to bitwise AND. If both bits in the compared position of the bit patterns are 0, the bit in the resulting bit pattern is 0, otherwise 1.

A = 5 = (101)<sub>2</sub> , B = 3 = (011)<sub>2</sub>  
A | B = (101)<sub>2</sub> | (011)<sub>2</sub> = (111)<sub>2</sub> = 7   

**XOR ( ^ )**: Bitwise XOR also takes two equal-length bit patterns. If both bits in the compared position of the bit patterns are 0 or 1, the bit in the resulting bit pattern is 0, otherwise 1.

A = 5 = (101)<sub>2</sub>, B = 3 = (011)<sub>2</sub>    
A ^ B = (101)<sub>2</sub> ^ (011)<sub>2</sub> = (110)<sub>2</sub> = 6

**Left Shift ( << )**: Left shift operator is a binary operator which shifts some number of bits, in the given bit pattern, to the left and appends 0 at the end. Left shift is equivalent to multiplying the bit pattern by 2<sup>k</sup> ( if we are shifting k bits ).  

**Right Shift (>>)** : Right shift operator is a binary operator which shifts some number of bits, in the given bit pattern, to the right and appends 1 at the end for signed numbers and append 0 at the end for unsigned numbers. Right shift is equivalent to dividing the bit pattern by 2<sup>k</sup> ( if we are shifting k bits ).

### How to check if a given number is a power of 2 ?  

Consider a number N and you need to find if N is a power of 2. A simple solution to this problem is to repeated divide N by 2 if N is even. If we end up with a 1 then N is a power of 2, otherwise not. There is a special case also. If N = 0 then it is not a power of 2. The time complexity of this method is O(log<sub>2</sub> N). But there's a better way of doing this, using bit manipulation.

Think of the binary representation of a number that is a power of 2. And now compare it with the binary representation of that number - 1.   
Example:  
2<sup>3</sup> = 8 = (1000)<sub>2</sub>.   
7 = (0111)<sub>2</sub>  

Consider a number x that we need to check for being a power for 2. Now think about the binary representation of (x-1). (x-1) will have all the bits same as x, except for the rightmost 1 in x and all the bits to the right of the rightmost 1.   
Binary representation of (x-1) can be obtained by simply flipping all the bits to the right of rightmost 1 in x and also including the rightmost 1 position.

So it can be observed that x&(x-1), for x that is a power of 2, will always be 0. We are sure that it won't be 0 for x that is not a power of 2. Hence we can come up with the following code:

```C++
bool isPowerOfTwo(int x)
    {
        // x will check if x == 0 and !(x & (x - 1)) will check if x is a power of 2 or not
        return (x && !(x & (x - 1)));
    }
```

In the above code && is logical AND, ! is logical NOT.

### Count the number of ones in the binary representation of the given number   

The basic approach to evaluate the binary form of a number is to traverse on it and count the number of ones. But this approach takes log<sub>2</sub>N of time in every case.

Why log<sub>2</sub>N ? As to get a number in its binary form, we have to divide it by 2, until it gets 0, which will take log<sub>2</sub>N of time.

With bitwise operations, we can use an algorithm whose running time depends on the number of ones present in the binary form of the given number. This algorithm is much better, as it will reach to log N, only in its worst case.

```C++
int count_one (int n)
        {
            while( n )
            {
            n = n&(n-1);
               count++;
            }
            return count;
    }
```
Why this algorithm works ? As explained in the previous algorithm, the relationship between the bits of x and x-1. So as in x-1, the rightmost 1 and bits right to it are flipped, then by performing x&(x-1), and storing it in x, will reduce x to a number containing number of ones(in its binary form) less than the previous state of x, thus increasing the value of count in each iteration.

Example: n = 23 = {10111}<sub>2</sub> .

1. Initially, count = 0.  
2. Now, n will change to n&(n-1). As n-1 = 22 = {10110}<sub>2</sub> , then n&(n-1) will be {10111}<sub>2</sub> & {10110}<sub>2</sub>, which will be {10110}<sub>2</sub> which is equal to 22. Therefore n will change to 22 and count to 1.
3. As n-1 = 21 = {10101}<sub>2</sub> , then n&(n-1) will be {10110}<sub>2</sub> & {10101}<sub>2</sub>, which will be {10100}<sub>2</sub> which is equal to 20. Therefore n will change to 20 and count to 2.
4. As n-1 = 19 = {10011}<sub>2</sub> , then n&(n-1) will be {10100}<sub>2</sub> & {10011}<sub>2</sub>, which will be {10000}<sub>2</sub> which is equal to 16. Therefore n will change to 16 and count to 3.
5. As n-1 = 15 = {01111}<sub>2</sub> , then n&(n-1) will be {10000}<sub>2</sub> & {01111}<sub>2</sub>, which will be {00000}<sub>2</sub> which is equal to 0. Therefore n will change to 0 and count to 4.
6. As n = 0, the the loop will terminate and gives the result as 4.  

Time Complexity: O(K), where K is the number of one's present in the binary form of the given number.

### Check if the i<sup>th<sup/> bit is set in the binary form of the given number

To check if the i<sup>th<sup/> bit is set or not (1 or not), we can use AND operator. How?

Let’s say we have a number N, and to check whether it’s i<sup>th<sup/> bit is set or not, we can AND it with the number 2<sup>i<sup/>. The binary form of 2<sup>i<sup/> contains only i<sup>th<sup/> bit as set (or 1), else every bit is 0 there. When we will AND it with N, and if the i<sup>th<sup/> bit of N is set, then it will return a non zero number ( 2<sup>i<sup/> to be specific), else 0 will be returned.

Using Left shift operator, we can write 2<sup>i<sup/> as 1 << i . Therefore:

```C++
 bool check (int N)
    {
        if( N & (1 << (i - 1) )
            return true;
        else
            return false;
    }
```

Example: Let’s say N = 20 = {10100}<sub>2<sub/>.  
Now let’s check if it’s 2nd bit is set or not(starting from 0).  
For that, we have to AND it with 2<sup>2<sup/> = 1 << 2 = {100}<sub>2<sub/>.

{10100}<sub>2<sub/> & {100}<sub>2<sub/> = {100}<sub>2<sub/> = 4(non-zero number), which means it’s 2nd bit is set.

### Property of XOR:

For a given bit position in 2 operands, XOR gives 1 if the 2 bits are different, and 0 if they're the same. Hence x^x = 0, and 0^x = x.

## Primality

This is one of the most important concepts that you'll encounter in the world of competitive programming.  

A number is said to be prime if it's divisible only by 1 and itself.

For example, 2,3 and 5 are some prime numbers. We'll now look into ways to determine whether a number is prime or not.

One of the most naive algorithms to find out if a number n is prime of not would be to run a loop from 2 to n-1, checking if any number divides the number. If any number does divide n, it's a composite number. Else it's a prime. A simple implementation in C++ would be,

```C++
bool isPrime(int x)
{
    for(int i=2;i<x;i++)
    {
        if(x%i == 0)
            return false;
    }
    return true;
}
```

But there are ways to make this faster. This loop doesn't need to run until n-1. We can derive that there will be no factor greater than n/2(excluding itself). Hence the loop can run until n/2 and still give us the right answer.

For example, the factors of 10 are, 1 2 3 5 10

We can see that the largest factor excluding 10 is 5. The implementation in C++ would look something like,

```C++
bool isPrime(int x)
{
    for(int i=2;i<x/2;i++)
    {
        if(x%i == 0)
            return false;
    }
    return true;
}
```
We can still make this faster. Notice that both the above implementations still visit all the possible proper factors. But to test whether a number's primality, we don't need to check for all possible factors. Consider two proper factors a and b of a number n, such that,

a*b = n

We can prove by contradiction that one of them will be lesser than or equal to sqrt(n).   
Using this theorem, we can reduce the loop even further to check until sqrt(n) for any possible divisors. The implementation would be,

```C++
bool isPrime(int x)
{
    for(int i=0;i*i<=x;i++)
    {
        if(x%i == 0)
            return false;
    }
    return true;
}
```

Notice that in this implementation, we hit only half the number of proper divisors.   
There are many more algorithms for primality test like Fermat's little theorem, Miller-Rabin test, Solovay-Strassen. But we will not look into these just yet.

