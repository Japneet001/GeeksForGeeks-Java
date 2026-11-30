## 01. Count Paths Between Two Vertices

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/possible-paths-between-2-vertices-1587115620/1)

### Problem Description

**Task:** Given a Directed Acyclic Graph (DAG) with V vertices numbered from 0 to V - 1, represented by an adjacency list adj[][], where adj[i] contains all vertices reachable from vertex i through a directed edge. You are also given two vertices u and v, count the total number of distinct paths from vertex u to vertex v. If no path exists between vertex u and vertex v, return 0.Note: Since the number of distinct paths can be very large, return modulo 10⁹ + 7.Examples:Input: adj[][] = [[1, 2, 4], [3, 4], [4], [2], []], u = 0, v = 4Output: 4

#### Examples

##### Example 1

- **Explanation:** There are 4 paths from 0 to 4. 0 - > 4 0 - > 1 - > 4 0 - > 2 - > 4 0 - > 1 - > 3 - > 2 - > 4.

##### Example 2

- **Input:**
```text
adj[][] = [[1, 3], [2, 3], [3], []], u = 0, v = 3Output: 3 There are 3 paths from 0 to 3. 0 - > 3 0 - > 1 - > 3 0 - > 1 - > 2 - > 3.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V + E)
- **Expected Auxiliary Space Complexity:** O(V + E)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-11-30 22:25:40
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
    static final int MOD = 1000000007;

    private int dfs(ArrayList<ArrayList<Integer>> adj, int curr, int target, int[] dp) {
        if (curr == target) {
            return 1;
        }
        if (dp[curr] != -1) {
            return dp[curr];
        }

        long ways = 0;
        for (int nxt : adj.get(curr)) {
            ways = (ways + dfs(adj, nxt, target, dp)) % MOD;
        }
        return dp[curr] = (int) ways;
    }

    public int countPaths(ArrayList<ArrayList<Integer>> adj, int u, int v) {
        // code here

        int n = adj.size();
        int[] dp = new int[n];
        Arrays.fill(dp, -1);
        return dfs(adj, u, v, dp);
    }
}
```

*Generated on: 11/30/2026, 10:26:07 PM*