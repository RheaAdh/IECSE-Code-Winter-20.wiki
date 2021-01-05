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

## Sieve of Eratosthenes

**Sieve of Eratosthenes** is a very simple algorithm for finding all prime numbers up to a given limit.

In this algorithm, we start from the number 2 and keep marking the composites which are the multiples of a prime. For example, if we were trying to find the primes below 11. Let the flag array be initialized to zero. The flag array signifies the compositeness of each number. It is set to 1 if it is a composite number, otherwise zero.

| Iteration | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| ----------|---|---|---|---|---|---|---|---|--|----|----|
|           |   |   |   |   |   |   |   |   |  |    |    |
|           |   |   |   |   |   |   |   |   |  |    |    |
|           |   |   |   |   |   |   |   |   |  |    |    |
|           |   |   |   |   |   |   |   |   |  |    |    |
|           |   |   |   |   |   |   |   |   |  |    |    |
|           |   |   |   |   |   |   |   |   |  |    |    |
|           |   |   |   |   |   |   |   |   |  |    |    |
