## 01. Ancestor Nodes in DAG

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/ancestor-nodes-in-dag/1)

### Problem Description

**Task:** Given a Directed Acyclic Graph (DAG) with V vertices numbered from 0 to V - 1, represented as an adjacency list adj[][], where adj[u] contains all vertices directly reachable from vertex u.Return a 2D array containing all ancestors of each vertex, sorted in ascending order.A vertex u is considered an ancestor of vertex v if there exists a directed path from u to v in the graph.Examples:Input: adj[][] = [[4], [2], [], [], [1, 3]]Output: [[], [0, 4], [0, 1, 4], [0, 4], [0]]

#### Examples

##### Example 1

- **Explanation:** There is no ancestor of 0. Ancestors of 1 are 0, 4. Ancestors of 2 are 0, 1, 4. Ancestors of 3 are 0, 4. Ancestors of 4 is 0.

##### Example 2

- **Input:**
```text
adj[][] = [[1, 2], [2], [3], []]Output: [[], [0], [0, 1], [0, 1, 2]] There is no ancestor of 0. Ancestors of 1 is 0. Ancestors of 2 are 0, 1. Ancestors of 3 are 0, 1, 2.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V * (V + E))
- **Expected Auxiliary Space Complexity:** O(V^2)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-06 23:39:56
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
    public void dfs(int node , ArrayList<ArrayList<Integer>> adj , boolean[] canCover){
        canCover[node] = true;

        for(int nei : adj.get(node)){
            if(!canCover[nei]){
                dfs(nei , adj , canCover);
            }
        }
    }
    public ArrayList<ArrayList<Integer>> findAncestors(
        ArrayList<ArrayList<Integer>> adj) {
        // Code here

        //reverse the edges
        ArrayList<ArrayList<Integer>> newAdj = new ArrayList<>();
        int V = adj.size();
        for(int i = 0 ; i < V ; i++){
            newAdj.add(new ArrayList<>());
        }

        for(int u = 0 ; u < V ; u++){
            for(int v : adj.get(u)){
                newAdj.get(v).add(u);
            }
        }

        ArrayList<ArrayList<Integer>> res = new ArrayList<>();

        for(int i = 0; i < V ; i++){
            boolean[] canCover = new boolean[V];
            dfs(i , newAdj , canCover);
            ArrayList coverList = new ArrayList<>();

            for(int v = 0 ; v < V ; v++){
                if(i != v && canCover[v]){
                    coverList.add(v);
                }
            }
            res.add(coverList);

        }
        return res;
    }
}
```

*Generated on: 12/6/2026, 11:40:34 PM*