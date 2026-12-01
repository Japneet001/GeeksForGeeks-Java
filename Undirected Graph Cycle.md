## 01. Undirected Graph Cycle

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/detect-cycle-in-an-undirected-graph/1)

### Problem Description

**Task:** Given an undirected graph with V vertices numbered from 0 to V - 1, represented by an adjacency list adj[][], where adj[u] contains all vertices adjacent to vertex u, find if the graph contains a cycle.Return true if the graph contains a cycle; otherwise, return false.Note: The graph may consist of multiple connected components.Examples:Input: adj[][] = [[1, 2], [0, 2], [0, 1, 3], [2]]

#### Examples

##### Example 1

- **Output:**
```text
true 1 - > 2 - > 0 - > 1 is a cycle.
```

##### Example 2

- **Input:**
```text
adj[][] = [[1], [0, 2], [1, 3], [2]]
```
- **Output:**
```text
false No cycle in the graph.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V + E)
- **Expected Auxiliary Space Complexity:** O(V)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-01 22:38:36
- **Status:** Correct
- **Marks:** 4

```java
class Solution {

    boolean dfs(int node,int par,ArrayList<ArrayList<Integer>>adj,boolean[]vis){

        vis[node]=true;

        for(int it:adj.get(node)){

            if(!vis[it]){

          if(dfs(it,node,adj,vis))

          return true;

            }else if(it!=par){

                return true;

            }

        }

        return false;

    }

    public boolean isCycle(ArrayList<ArrayList<Integer>>adj) {

    int V=adj.size();

     boolean[]vis=new boolean[V];

     for(int i=0;i<V;i++){

         if(!vis[i]){

             if(dfs(i,-1,adj,vis)) return true;

         }

     }

     return false; 



    }

}
```

*Generated on: 12/1/2026, 10:39:14 PM*