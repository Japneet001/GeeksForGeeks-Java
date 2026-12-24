## 01. Longest Equal Subarray with K Increments

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/longest-equal-subarray-with-at-most-k-increments/1)

### Problem Description

**Task:** Given an array arr[] of positive integers and an integer k, find the maximum length of a contiguous subarray whose elements can be made equal using at most k increments.In one operation, you can increment any element of the array by 1. An element can be incremented multiple times, but the total number of operations must not exceed k.Note: You can only increase the elements, not decrease them.Examples:Input: arr[] = [2, 4, 8, 5, 9, 6], k = 6Output: 3Explanation: The subarray [8, 5, 9] can be converted into [9, 9, 9] using 5 increments. Hence, the maximum possible length is 3.Input: arr[] = [2, 2, 4], k = 10Output: 3Explanation: The entire array can be converted into [4, 4, 4] using 4 increments.Input: arr[] = [1, 2, 3, 4], k = 2Output: 2Explanation: The subarray [1, 2] can be converted into [2, 2] using 1 increment. No subarray of length 3 can be made equal within 2 increments.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-24 20:45:28
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
    public int longestEqualK(int[] arr, int k) {
        int n = arr.length;
        Deque<Integer> dq = new ArrayDeque<>();

        long sum = 0;
        int left = 0, ans = 0;

        for (int right = 0; right < n; right++) {
            sum += arr[right];

            while (!dq.isEmpty() && arr[dq.peekLast()] <= arr[right]) {
                dq.pollLast();
            }
            dq.offerLast(right);

            while ((long) arr[dq.peekFirst()] * (right - left + 1) - sum > k) {
                sum -= arr[left];

                if (dq.peekFirst() == left) {
                    dq.pollFirst();
                }
                left++;
            }

            ans = Math.max(ans, right - left + 1);
        }

        return ans;
    }
}
```

*Generated on: 12/24/2026, 8:46:49 PM*