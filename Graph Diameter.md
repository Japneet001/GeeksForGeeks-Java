## 01. Graph Diameter

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/diameter-of-a-graph/1)

### Problem Description

**Task:** Given an undirected connected graph with V vertices numbered from 0 to V - 1, represented as an adjacency list adj[][], where adj[u] contains all vertices directly connected to vertex u.Find the diameter of the graph. Diameter of a graph is the number of edges in the longest path between any two vertices in the graph.Note: The graph does not contain any cycles.Examples:Input: adj[][] = [[1, 4], [0, 3, 2], [1, 5], [1], [0], [2]] Output: 4

#### Examples

##### Example 1

- **Explanation:** The longest path in the graph is from vertices 4 to vertices 5 (4 - > 0 - > 1 - > 2 - > 5).Input: adj[][] = [[2, 4, 3], [3, 6], [0], [0, 1, 5], [0], [3], [1]] Output: 4Explanation: The longest path in the graph is from vertices 2 to vertices 6 (2 - > 0 - > 3 - > 1 - > 6).

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V + E)
- **Expected Auxiliary Space Complexity:** O(V)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-11 23:00:32
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
    int ans=0;
    public int diameter(ArrayList<ArrayList<Integer>> adj) {
        // Code here
        int [] visited = new int[adj.size()];
        dfs(adj, visited, 0);
        return ans;
    }

    int dfs(ArrayList<ArrayList<Integer>> adj, int [] visited, int src){
        visited[src] = 1;

        int temp1 = 0;
        for(int nbr: adj.get(src)){
            if(visited[nbr] != 1){
                int temp2 = 1 + dfs(adj, visited, nbr);
                ans = Math.max(ans, temp1+temp2);

                if(temp2 >= temp1){
                    temp1 = temp2;
                }
            }
        }

        return temp1;
    }
}
```

*Generated on: 12/11/2026, 11:01:01 PM*