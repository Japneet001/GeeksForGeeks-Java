## 01. Sum of Subarray Ranges

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/sum-of-subarray-ranges--102202/1)

### Problem Description

**Task:** Given an integer array arr[], find the sum of the ranges of all possible non-empty subarrays. The range of a subarray is defined as the difference between its maximum and minimum elements (i.e., maximum - minimum).Note: The sum of all subarray ranges is guaranteed to fit in a 32-bit signed integer.Examples:Input: arr[] = [1, 2, 3]Output: 4Explanation: All possible non-empty subarrays and their corresponding ranges are:[1] - > 1 - 1 = 0[2] - > 2 - 2 = 0[3] - > 3 - 3 = 0[1, 2] - > 2 - 1 = 1[2, 3] - > 3 - 2 = 1[1, 2, 3] - > 3 - 1 = 2Therefore, the sum of all subarray ranges is 0 + 0 + 0 + 1 + 1 + 2 = 4.Input: arr[] = [-32, 0, -2, 72]Output: 318Explanation: All possible non-empty subarrays and their corresponding ranges are:[-32] - > -32 - (-32) = 0[0] - > 0 - 0 = 0[-2] - > -2 - (-2) = 0[72] - > 72 - 72 = 0[-32, 0] - > 0 - (-32) = 32[0, -2] - > 0 - (-2) = 2[-2, 72] - > 72 - (-2) = 74[-32, 0, -2] - > 0 - (-32) = 32[0, -2, 72] - > 72 - (-2) = 74[-32, 0, -2, 72] - > 72 - (-32) = 104Therefore, the sum of all subarray ranges is 0 + 0 + 0 + 0 + 32 + 2 + 74 + 32 + 74 + 104 = 318.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-28 23:06:59
- **Status:** Correct
- **Marks:** 4

```java
class Solution {

    public static int[] findNGE(int[] nums) {

        int n = nums.length;
        int[] next = new int[n];

        Stack<Integer> stk = new Stack <> ();
        for(int i=n-1; i>=0; i--) {
            while(!stk.isEmpty() && nums[stk.peek()] <= nums[i]) {
                stk.pop();
            }

            next[i] = stk.isEmpty() ? n : stk.peek();
            stk.push(i);
        }

        return next;
    }

    public static int[] findNSE(int[] nums) {

        int n = nums.length;
        int[] next = new int[n];

        Stack<Integer> stk = new Stack <> ();
        for(int i=n-1; i>=0; i--) {
            while(!stk.isEmpty() && nums[stk.peek()] >= nums[i]) {
                stk.pop();
            }

            next[i] = stk.isEmpty() ? n : stk.peek();
            stk.push(i);
        }

        return next;
    }

    public static int[] findPGE(int[] nums) {

        int n = nums.length;
        int[] prev = new int[n];

        Stack<Integer> stk = new Stack <> ();
        for(int i=0; i<n; i++) {

            while(!stk.isEmpty() && nums[stk.peek()] < nums[i]) {
                stk.pop();
            }

            prev[i] = stk.isEmpty() ? -1 : stk.peek();
            stk.push(i);
        }

        return prev;
    }

    public static int[] findPSE(int[] nums) {

        int n = nums.length;
        int[] prev = new int[n];

        Stack<Integer> stk = new Stack <> ();
        for(int i=0; i<n; i++) {

            while(!stk.isEmpty() && nums[stk.peek()] > nums[i]) {
                stk.pop();
            }

            prev[i] = stk.isEmpty() ? -1 :stk.peek();
            stk.push(i);
        }

        return prev;
    }

    public static long sumOfMinSubarray(int[] nums) {

        int n = nums.length;

        int[] nse = findNSE(nums);
        int[] pse = findPSE(nums);

        long sum = 0;

        for(int i=0; i<n; i++) {
            sum += (i - pse[i]) * (nse[i] - i) * nums[i];
        }

        return sum;
    }

    public static long sumOfMaxSubarray(int[] nums) {

        int n = nums.length;

        int[] nge = findNGE(nums);
        int[] pge = findPGE(nums);

        long sum = 0;

        for(int i=0; i<n; i++) {
            sum += (i - pge[i]) * (nge[i] - i) * nums[i];
        }

        return sum;
    }

    public int subarrayRanges(int[] nums) {
        // code here

        int n = nums.length;

        return (int) (sumOfMaxSubarray(nums) - sumOfMinSubarray(nums));
    }
}
```

*Generated on: 12/28/2026, 11:07:38 PM*