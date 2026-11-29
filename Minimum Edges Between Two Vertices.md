## 01. Minimum Edges Between Two Vertices

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/minimum-number-of-edges-between-two-vertices/1)

### Problem Description

**Task:** Given an undirected graph represented by an adjacency list adj[][] and two vertices u and v, find the minimum number of edges in a path from vertex u to vertex v. If no path exists between the two vertices, return -1.Examples:Input: adj[][] = [[1], [0, 2], [1, 3], [2, 4, 5], [3, 5], [4, 3]], u = 2, v = 5Output: 2Explanation: The path between vertex 2 and vertex 5: 2 - > 3 - > 5, has 2 edges.Input: adj[][] = [[2, 3], [2], [1, 0], [0], [5], [4]], u = 1, v = 5Output: -1

#### Examples

##### Example 1

- **Explanation:** There is no path between the two vertices.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V + E)
- **Expected Auxiliary Space Complexity:** O(V)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-11-29 22:43:25
- **Status:** Correct
- **Marks:** 2

```java
class Solution {
    public int minEdges(ArrayList<ArrayList<Integer>> adj, int u, int v) {
        // code here
        int n = adj.size();
            boolean[] vis = new boolean[n];
            Queue<int[]> que = new LinkedList<>();

            que.offer(new int[]{u, 0});
            vis[u] = true;

            while (!que.isEmpty()) {
                int x = que.peek()[0];
                int edges = que.poll()[1];

                for (int y : adj.get(x)) {
                    if (y == v) return edges+1;
                    if (!vis[y]) {
                        que.offer(new int[]{y, edges+1});
                        vis[y] = true;
                    }
                }
            }

            return -1;
    }
}
```

*Generated on: 11/29/2026, 10:43:53 PM*