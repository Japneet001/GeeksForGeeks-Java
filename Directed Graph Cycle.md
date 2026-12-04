## 01. Directed Graph Cycle

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/detect-cycle-in-a-directed-graph/1)

### Problem Description

**Task:** Given a directed graph with V vertices, numbered from 0 to V - 1, represented by an adjacency list adj[][], where adj[u] contains all vertices reachable from vertex u through a directed edge, check whether the graph contains a cycle.Return true if cycle exists, otherwise; return false.Note: The graph may have multiple connected components. Self-loops are allowed, but repeated edges are not allowed.Examples:Input: adj[][] = [[1], [2], [0, 3], []]

#### Examples

##### Example 1

- **Output:**
```text
false
```
- **Explanation:** The graph does not contain any cycle.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V + E)
- **Expected Auxiliary Space Complexity:** O(V)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-04 23:40:34
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
    public boolean isCyclic(ArrayList<ArrayList<Integer>> adj) {
        int[] indegree = new int[adj.size()];
                for (var neighbors : adj) {
                    for (int neighbor : neighbors) {
                        indegree[neighbor]++;
                    }
                }

                var ready = new ArrayDeque<Integer>();
                for (int vertex = 0; vertex < indegree.length; vertex++) {
                    if (indegree[vertex] == 0) {
                        ready.add(vertex);
                    }
                }

                int processed = 0;
                while (!ready.isEmpty()) {
                    int vertex = ready.remove();
                    processed++;
                    for (int neighbor : adj.get(vertex)) {
                        indegree[neighbor]--;
                        if (indegree[neighbor] == 0) {
                            ready.add(neighbor);
                        }
                    }
                }

                return processed < adj.size();

    }
}
```

*Generated on: 12/4/2026, 11:41:01 PM*