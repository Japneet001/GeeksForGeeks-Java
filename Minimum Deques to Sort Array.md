## 01. Minimum Deques to Sort Array

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/minimum-deques-to-sort-an-array/1)

### Problem Description

**Task:** Given an array arr[] of distinct integers, find the minimum number of deques required to arrange the elements in increasing order.Process the elements from left to right. Each element must be inserted at either the front or the back of any existing deque, or into a new empty deque.Once inserted, an element cannot be moved or removed.After processing all elements, each deque must contain its elements in increasing order. The deques can be arranged in some order such that concatenating them gives the sorted array.Examples:Input: arr[] = [3, 6, 0, 9, 5, 4]Output: 2Explanation: After inserting 3, 6, 0, 9, deque holds [0, 3, 6, 9], and 5 cannot be inserted at either end while maintaining the increasing order. Hence, one deque is not enough. The elements can be arranged into two deques: [0, 3] and [4, 5, 6, 9]. Concatenating them forms a sorted array. Hence, the minimum number of deques required is 2.Input: arr[] = [50, 45, 55, 60, 65, 40, 70, 35, 30, 75]Output: 1Explanation: All elements can be inserted into a single deque to obtain [30, 35, 40, 45, 50, 55, 60, 65, 70, 75]. Hence, only one deque is required.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n log n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-26 10:57:15
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
    public int minDeques(int[] arr) {
        int n = arr.length;
        int[] sorted = arr.clone();
        Arrays.sort(sorted);

        TreeSet<Integer> seen = new TreeSet<>();
        List<int[]> intervals = new ArrayList<>();

        for (int num : arr) {
            int x = Arrays.binarySearch(sorted, num);
            Integer lower = seen.lower(x);
            Integer higher = seen.higher(x);

            if (lower != null && higher != null) {
                intervals.add(new int[]{lower, higher - 1});
            }
            seen.add(x);
        }

        intervals.sort((a, b) -> Integer.compare(a[1], b[1]));

        int cuts = 0;
        int lastCut = -1;

        for (int[] interval : intervals) {
            int left = interval[0];
            int right = interval[1];
            if (lastCut < left) {
                lastCut = right;
                cuts++;
            }
        }
        return cuts + 1;
    }
};
```

*Generated on: 12/26/2026, 10:58:17 AM*