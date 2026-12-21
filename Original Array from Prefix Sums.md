## 01. Original Array from Prefix Sums

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/original-array-from-prefix-sums/1)

### Problem Description

**Task:** Given an array presum[] representing the prefix sums of an original array, reconstruct and return the original array.The prefix sum at index i represents the sum of all elements from index 0 to i in the original array.Examples:Input: presum[] = [5, 7, 10, 11, 18]Output: [5, 2, 3, 1, 7]Explanation: The given presum array [5, 7, 10, 11, 18] is sum of prefixes of [5, 2, 3, 1, 7] Prefix sum array for the output array can be validated as {5, 5+2, 5+2+3, 5+2+3+1, 5+2+3+1+7} = {5, 7, 10, 11, 18}Input: presum[] = [45, 57, 63, 78, 89, 97]Output: [45, 12, 6, 15, 11, 8]Explanation: The given presum array [45, 57, 63, 78, 89, 97] is sum of prefixes of [45, 12, 6, 15, 11, 8]. Prefix sum array for the output array can be validated as {45, 45+12, 45+12+6, 45+12+6+15, 45+12+6+15+11, 45+12+6+15+11+8} = [45, 57, 63, 78, 89, 97]

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-21 23:00:34
- **Status:** Correct
- **Marks:** 2

```java
class Solution {
    public ArrayList<Integer> decodeArray(int[] presum) {
        // code here
        ArrayList<Integer> ans = new ArrayList<>();
        ans.add(presum[0]);
        int n = presum.length;

        for(int i = 1 ; i < n ; i++){
            int diff = presum[i]-presum[i-1];
            ans.add(diff);
        }

        return ans;
    }
}
```

*Generated on: 12/21/2026, 11:01:36 PM*