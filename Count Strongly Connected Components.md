## 01. Count Strongly Connected Components

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/strongly-connected-components-kosarajus-algo/1)

### Problem Description

**Task:** Given a directed graph with V vertices labeled from 0 to V - 1, represented by an adjacency list adj[][], find the number of strongly connected components (SCCs) in the graph.A strongly connected component is a maximal set of vertices in which every vertex is reachable from every other vertex in the same set.Examples:Input: adj[][] = [[1], [2], [0, 3], [4], [3, 5], []]Output: 3Explanation: The strongly connected components are: {0, 1, 2}, {3, 4} and {5}. Therefore, the total number of SCCs is 3.

#### Examples

##### Example 1

- **Input:**
```text
adj[][] = [[1], [2], [0]]Output: 1
```
- **Explanation:** All of the nodes are connected to each other. So, there's only one SCC.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V + E)
- **Expected Auxiliary Space Complexity:** O(V + E)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-05 22:58:49
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
    private int timer = 0;
    private int res = 0;
    private int top = 0;

    private void dfs(int u, ArrayList<ArrayList<Integer>> adj, int[] tin,
                     int[] low, int[] st, boolean[] inSt) {
        tin[u] = low[u] = timer++;
        st[top++] = u;
        inSt[u] = true;

        for (int v : adj.get(u)) {
            if (tin[v] == -1) {
                dfs(v, adj, tin, low, st, inSt);
                if (low[v] < low[u]) low[u] = low[v];
            } else if (inSt[v]) {
                if (tin[v] < low[u]) low[u] = tin[v];
            }
        }

        if (low[u] == tin[u]) {
            res++;
            while (true) {
                int v = st[--top];
                inSt[v] = false;
                if (v == u) break;
            }
        }
    }

    public int countSCC(ArrayList<ArrayList<Integer>> adj) {
        int n = adj.size();
        int[] tin = new int[n];
        Arrays.fill(tin, -1);
        int[] low = new int[n];
        int[] st = new int[n];
        boolean[] inSt = new boolean[n];

        timer = 0;
        res = 0;
        top = 0;

        for (int i = 0; i < n; i++) {
            if (tin[i] == -1) {
                dfs(i, adj, tin, low, st, inSt);
            }
        }

        return res;
    }
}
```

*Generated on: 12/5/2026, 11:02:04 PM*