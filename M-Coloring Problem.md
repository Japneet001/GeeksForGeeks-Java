## 01. M-Coloring Problem

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/m-coloring-problem-1587115620/1)

### Problem Description

**Task:** Given an undirected graph consisting of V vertices numbered from 0 to V - 1, represented by an adjacency list adj[][], and an integer m, check whether the graph can be colored using at most m different colors such that no two adjacent vertices have the same color.Note: The graph may be connected or disconnected.Examples:Input: adj[][] = [[1, 3, 2], [0, 3], [3, 0], [1, 2, 0]], m = 3

#### Examples

##### Example 1

- **Output:**
```text
true
```
- **Explanation:** It is possible to color the given graph using 3 colors, for example, one of the possible ways vertices can be colored as follows:Vertex 0: Color 1 Vertex 1: Color 2 Vertex 2: Color 2 Vertex 3: Color 3

##### Example 2

- **Input:**
```text
adj[][] = [[1, 2], [0, 2], [0, 1]], m = 2
```
- **Output:**
```text
falseExplanation: It is not possible to color the given graph using only 2 colors because vertices 0, 1, and 2 form a triangle.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O( V  * m ^ V))
- **Expected Auxiliary Space Complexity:** O(V)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-03 22:19:09
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
    public boolean graphColoring(ArrayList<ArrayList<Integer>> adj, int m) {
        return colorVertex(0, adj, new int[adj.size()], m, 0);
    }

    private boolean colorVertex(int vertex, ArrayList<ArrayList<Integer>> adj,
                                int[] colors, int limit, int usedColors) {
        if (vertex == adj.size()) {
            return true;
        }

        int forbidden = 0;
        for (int neighbor : adj.get(vertex)) {
            if (neighbor == vertex) {
                return false;
            }
            if (colors[neighbor] != 0) {
                forbidden |= 1 << colors[neighbor];
            }
        }

        int lastColor = Math.min(limit, usedColors + 1);
        for (int color = 1; color <= lastColor; color++) {
            if ((forbidden & (1 << color)) != 0) {
                continue;
            }

            colors[vertex] = color;
            if (colorVertex(vertex + 1, adj, colors, limit, Math.max(usedColors, color))) {
                return true;
            }
            colors[vertex] = 0;
        }
        return false;
    }
}
```

*Generated on: 12/3/2026, 10:19:35 PM*