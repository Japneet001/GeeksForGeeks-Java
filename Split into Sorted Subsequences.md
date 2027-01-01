## 01. Split into Sorted Subsequences

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/split-into-subsequences/1)

### Problem Description

**Task:** Given an arr[] of integers, partition the array into the minimum number of subsequences such that every subsequence is strictly decreasing. Return the minimum number of subsequences required. Note: A subsequence is formed by deleting zero or more elements from the array without changing the relative order of the remaining elements.Examples:Input: arr[] = [3, 5, 1, 2]

#### Examples

##### Example 1

- **Output:**
```text
2
```
- **Explanation:** We can split the array into two subsequences. [3, 1], [5, 2] Both are strictly decreasing subsequence.

##### Example 2

- **Input:**
```text
arr[] = [3, 3, 3]
```
- **Output:**
```text
3
```
- **Explanation:** We need strictly decreasing subsequences so 3 subsequence is required i.e. [3], [3] and [3].

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n log n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2027-01-01 23:49:44
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
    public int minDecreasingSub(ArrayList<Integer> arr) {
        // code here
        ArrayList<Integer> tails=new ArrayList<>();
        for(int current:arr){
            //Binary Search
            int left=0,right=tails.size();
            while(left<right){
                int mid=left+(right-left)/2;
                if(tails.get(mid)<=current){
                    left=mid+1;
                }else{
                    right=mid;
                }

            }
            if(left==tails.size()){
                tails.add(current);
            }else{
                tails.set(left,current);
            }
        }
        return tails.size();

    }
}
```

*Generated on: 1/1/2027, 11:51:20 PM*