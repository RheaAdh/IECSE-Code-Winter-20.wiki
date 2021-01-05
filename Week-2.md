# Basic Maths for Competitive Programming

## GCD and LCM

The GCD (Greatest Common Divisor) of two numbers is defined as the largest integer that divides both the numbers. For example, 2 is the GCD of 4 and 6. From this concept, follows something called co-primes. Two numbers are said to be co-prime if their GCD is 1. For example, 9 and 8 are co-primes because their GCD is 1.

LCM (Least Common Multiple) is defined as the smallest integer that is divisible by both the numbers. For example, 10 is the LCM of 2 and 5.

**Euclid's Algorithm**

Consider two numbers a and b. The procedure of Euclid's algorithm can be broken down into a sequence of equations,

a = q<sub>0</sub>b + r<sub>0</sub>  
b = q<sub>1</sub>r<sub>0</sub> + r<sub>1</sub>   
r<sub>0</sub> = q<sub>2</sub>r<sub>1</sub> + r<sub>2</sub>   
r<sub>1</sub> = q<sub>3</sub>r<sub>2</sub> + r<sub>3</sub>   

     