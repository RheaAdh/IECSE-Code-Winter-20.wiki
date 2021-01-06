# Modular Arithmetic

Modular Arithmetic is another important concept in the field of computer science. For example, we use modular arithmetic to manage the problem of overflow in data types. To fully understand modular arithmetic, we'll define a relation on the set of integers that is compatible with operations addition, subtraction and multiplication. The relation can be defined as,

       a ≡ b (mod n)

The number n is defined as the modulus of congruence. The congruence relation can be written as,

       a = kn+ b,

b need not be the remainder of the division of a by n. More precisely, what the above statement asserts is that a and b have the same remainder when divide by n. That is,

       a = pn + r,

       b = qn + r,

Subtracting both the equations,

       a - b = kn

For example,

       38 ≡ 14 (mod 12)

This asserts that both 38 and 14 give us the same remainder when divided by 12. Now that we have defined what the relation is, let's define some of the important properties of this relation.

  * Reflexivity : In mathematics, a binary relation R over a set X is reflexive if it relates every element of X to itself. Formally, this may be written ∀x ∈ X : x R x, or as I ⊆ R where I is the identity relation on X.
* Symmetry : An example is the relation "is equal to", because if a = b is true then b = a is also true. Formally, a binary relation R over a set X is symmetric if and only if:

       ∀a, b ∈ X(aRb ⟺ bRa)

* Transitivity : a relation between three elements such that if it holds between the first and second and it also holds between the second and third it must necessarily hold between the first and third

Some properties to note :

1. if a+b = c, then a (mod N) +b (mod N) ≡ c (mod N)
2. if a ≡ b (mod N), then a + k (mod N) = b + k (mod N) for any integer k.
3. if a = b (mod N) and c = d (mod N), then a + c ≡ b + d (mod N)
4. if a ≡ b (mod N), then -a ≡ -b (mod N)
5. <a href="https://www.geeksforgeeks.org/modular-exponentiation-power-in-modular-arithmetic/">Modular Exponentiation</a> , you may find the derivation <a href="https://www.khanacademy.org/computing/computer-science/cryptography/modarithmetic/a/fast-modular-exponentiation">here</a>.

# Modular Inverse

### What is a modular inverse?

In modular arithmetic we do not have a division operation. However, we do have modular inverses.

* The modular inverse of A (mod C) is A^-1
* (A _ A^-1) ≡ 1 (mod C) or equivalently (A _ A^-1) mod C = 1
* Only the numbers coprime to C (numbers that share no prime factors with C) have a modular inverse (mod C)

### How to find the modular inverse?

1] A <b>naive method</b> of finding a modular inverse for A (mod C) is:

step 1. Calculate A * B mod C for B values 0 through C-1

step 2. The modular inverse of A mod C is the B value that makes A * B mod C = 1

Note that the term B mod C can only have an integer value 0 through C-1, so testing larger values for B is redundant.

Check out the implementation <a href="https://www.geeksforgeeks.org/multiplicative-inverse-under-modulo-m/">here</a>


2] A better method would be to use <b>Fermat's little theorem</b>:

Fermat’s little theorem states that if p is a prime number, then for any integer a, the number a^p – a is an integer multiple of p.

We can use this theorem to calculate the modular inverse,

       a^(m-1) ≡ 1 (mod m)

If we multiply both sides with a^(-1), we get

       a^(-1) ≡ a^(m-2) (mod m)

Check out the implementation <a href="https://www.geeksforgeeks.org/fermats-little-theorem/">here</a>

# Map Structures

A <b>map</b> is a generalized array that consists of key-value-pairs. While the keys in an ordinary array are always the consecutive integers 0,1,...,n−1, where n is the size of the array, the keys in a map can be of any data type and they do not have to be consecutive values.

The following code creates a map where the keys are strings and the values are integers:

       map<string,int> m;
       m["monkey"] = 4;
       m["banana"] = 3;
       m["harpsichord"] = 9;
       cout << m["banana"] << "\n"; // 3

If the value of a key is requested but the map does not contain it, the key is automatically added to the map with a default value. For example, in the
following code, the key ”iecse” with value 0 is added to the map.

      map<string,int> m;
      cout << m["iecse"] << "\n"; // 0

The function count checks if a key exists in a map:

      if (m.count("iecse")) {
       // key exists
      }

The following code prints all the keys and values in a map:

      for (auto x : m) {
      cout << x.first << " " << x.second << "\n";
      }

To know more about maps in STL, refer <a href="https://www.geeksforgeeks.org/map-associative-containers-the-c-standard-template-library-stl/">this</a>

# Set Structures

A <b>set</b> is a data structure that maintains a collection of elements. The basic operations of sets are element insertion, search and removal. The
benefit of the set structure is that it maintains the order of the elements and provides functions that are not available in unordered_set.

The following code creates a set that contains integers, and shows some of the operations. The function insert adds an element to the set, the function count returns the number of occurrences of an element in the set, and the function erase removes an element from the set.

      set<int> s;
      s.insert(3);
      s.insert(2);
      s.insert(5);
      cout << s.count(3) << "\n"; // 1
      cout << s.count(4) << "\n"; // 0
      s.erase(3);
      s.insert(4);
      cout << s.count(3) << "\n"; // 0
      cout << s.count(4) << "\n"; // 1

A set can be used mostly like a vector, but it is not possible to access the elements using the [] notation. The following code creates a set, prints the
number of elements in it, and then iterates through all the elements:

      set<int> s = {2,5,6,8};
      cout << s.size() << "\n"; // 4
      for (auto x : s) {
      cout << x << "\n";
      }

An important property of sets is that all their elements are distinct. Thus, the function count always returns either 0 (the element is not in the set) or 1 (the element is in the set), and the function insert never adds an element to the set if it is already there. The following code illustrates this:

      set<int> s;
      s.insert(5);
      s.insert(5);
      s.insert(5);
      cout << s.count(5) << "\n"; // 1

The function erase removes all instances of an element from a multiset:

      s.erase(5);
      cout << s.count(5) << "\n"; // 0

To know more about sets in STL, refer <a href="https://www.geeksforgeeks.org/set-in-cpp-stl/">this</a>



