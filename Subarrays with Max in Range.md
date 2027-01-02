## 01. Subarrays with Max in Range

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/number-of-subarrays-with-maximum-values-in-given-range5949/1)

### Problem Description

**Task:** Given an integer array arr[] and two integers l and r, find the number of subarrays whose maximum element lies in the range [l, r] (inclusive).Examples:Input: arr[] = [1, 2, 3, 4, 5], l = 2, r = 5

#### Examples

##### Example 1

- **Output:**
```text
0
```
- **Explanation:** There is no subarray where the maximum is at least 5 and at most 7.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2027-01-02 23:57:48
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
    public int countSubarrays(int[] arr, int l, int r) {
        // code here
        int a = 0;
                int ans = 0;
                int b = 0;

                for (int num : arr) {
                    if (num > r) {
                        a = 0;
                        b = 0;
                    }
                    else if (num >= l) {
                        a++;
                        b= a;
                    }
                    else {
                        a++;
                    }

                    ans += b;
                }

                return ans;
    }
}
```

*Generated on: 1/2/2027, 11:58:35 PM*