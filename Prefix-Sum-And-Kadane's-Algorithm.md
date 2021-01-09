# Prefix Sum
A really common problem encountered in competitive programming can be solved using the concept of [prefix sum](https://www.geeksforgeeks.org/prefix-sum-array-implementation-applications-competitive-programming/). Given an array `arr[]` of size `n`, its prefix sum array is another array `prefixSum[]` of same size such that the value of `prefixSum[i]` is `arr[0] + arr[1] + arr[2] … arr[i]`.

    arr[] = {10, 20, 10, 5, 15}
    prefixSum[] = {10, 30, 40, 45, 60}

Now this prefix sum array has various applications. For example, if you now want to the sum of all elements in the range `[i,j]`, where `i<=j`, you could do it in just constant time (O(1)) by calculating `prefixSum[j] - prefixSum[i-1]`. This would otherwise take you linear time (O(N)), if you would have used the array by itself as you would have to traverse `[i,j]` each time.

# Kadane's Algorithm
This easily transitions us to another really important concept: Kadane's Algorithm. Now, this technique is considered a DP algorithm but it's pretty easy to understand and is very handy when solving problems. This is used to find the Largest Sum Contiguous Subarray in a given array.
Here is the problem statement, try to solve it on your own using what you've just learned (prefix sum). 
[Maximum Subarray Sum](https://leetcode.com/problems/maximum-subarray/)

[Here](https://www.geeksforgeeks.org/largest-sum-contiguous-subarray/) is the detailed implementation of Kadane's Algorithm.   
You can also refer to [this](https://www.youtube.com/watch?v=2MmGzdiKR9Y&feature=youtu.be) video to get a good understanding.

You can also try solving [this](https://www.geeksforgeeks.org/find-if-there-is-a-subarray-with-0-sum/) question to get a little more comfortable with the concept. 



