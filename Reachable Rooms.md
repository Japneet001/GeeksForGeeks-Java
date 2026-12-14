## 01. Reachable Rooms

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/kill-captain-america0228/1)

### Problem Description

**Task:** Given a directed graph with n rooms and unidirectional gates represented by a 2D array gates[][], where each gate connects one room to another, find the number of rooms that are reachable from all other rooms.A room is considered reachable from another room if there exists a direct gate or a path consisting of one or more gates connecting them.Return the total number of rooms that can be reached from every other room.Examples:Input: n = 5, gates[][] = [[1, 2], [2, 3], [3, 4], [4, 3], [5, 4]]

#### Examples

##### Example 1

- **Output:**
```text
1Explanation: There is a directed gate from room 1 to room 2. Therefore, room 2 is reachable from every other room, whereas room 1 is not reachable from room 2. Hence, the answer is 1.
```
- **Explanation:** Vertices 3 and 4 are reachable from all rooms. Rooms 3 and 4 form a cycle, so each of them is reachable from the other. Also, rooms 1, 2, and 5 can reach this group of rooms. Input: n = 2, gates[][] = [[1, 2]]

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n + m)
- **Expected Auxiliary Space Complexity:** O(n + m)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-14 23:06:24
- **Status:** Correct
- **Marks:** 8

```java
class Solution {
    public int reachableRooms(int n, int[][] gates) {
        // 1-indexed adjacency lists for original and reversed graphs
        List<List<Integer>> adj = new ArrayList<>(n + 1);
        List<List<Integer>> revAdj = new ArrayList<>(n + 1);

        for (int i = 0; i <= n; i++) {
            adj.add(new ArrayList<>());
            revAdj.add(new ArrayList<>());
        }

        for (int[] gate : gates) {
            int u = gate[0];
            int v = gate[1];
            adj.get(u).add(v);
            revAdj.get(v).add(u);
        }

        // Step 1: Order vertices by finish time using DFS on original graph
        boolean[] visited = new boolean[n + 1];
        Deque<Integer> stack = new ArrayDeque<>();

        for (int i = 1; i <= n; i++) {
            if (!visited[i]) {
                dfs1(i, adj, visited, stack);
            }
        }

        // Step 2: Find SCCs using DFS on reversed graph in reverse finish order
        int[] sccId = new int[n + 1];
        Arrays.fill(sccId, -1);
        int sccCount = 0;

        while (!stack.isEmpty()) {
            int curr = stack.pop();
            if (sccId[curr] == -1) {
                dfs2(curr, revAdj, sccId, sccCount);
                sccCount++;
            }
        }

        // Step 3: Calculate out-degrees of each SCC in the original condensation DAG
        int[] outDegree = new int[sccCount];
        for (int u = 1; u <= n; u++) {
            for (int v : adj.get(u)) {
                if (sccId[u] != sccId[v]) {
                    outDegree[sccId[u]]++;
                }
            }
        }

        // Step 4: Find the sink SCC (out-degree == 0)
        // If there is more than one sink SCC, no room is reachable from all others.
        int sinkScc = -1;
        for (int i = 0; i < sccCount; i++) {
            if (outDegree[i] == 0) {
                if (sinkScc != -1) {
                    return 0; // Multiple sink SCCs mean they cannot reach each other
                }
                sinkScc = i;
            }
        }

        // Step 5: Count how many rooms belong to this unique sink SCC
        int count = 0;
        for (int i = 1; i <= n; i++) {
            if (sccId[i] == sinkScc) {
                count++;
            }
        }

        return count;
    }

    private void dfs1(int u, List<List<Integer>> adj, boolean[] visited, Deque<Integer> stack) {
        visited[u] = true;
        for (int v : adj.get(u)) {
            if (!visited[v]) {
                dfs1(v, adj, visited, stack);
            }
        }
        stack.push(u);
    }

    private void dfs2(int u, List<List<Integer>> revAdj, int[] sccId, int currentScc) {
        sccId[u] = currentScc;
        for (int v : revAdj.get(u)) {
            if (sccId[v] == -1) {
                dfs2(v, revAdj, sccId, currentScc);
            }
        }
    }
}
```

*Generated on: 12/14/2026, 11:06:56 PM*