## 01. Bipartite Graph

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/bipartite-graph/1)

### Problem Description

**Task:** Given an undirected graph represented by an adjacency list adj[][], check whether the graph is bipartite or not.A bipartite graph is a graph whose vertices can be colored using two colors such that no two adjacent vertices have the same color. Equivalently, the vertices can be divided into two disjoint sets such that:Every edge connects a vertex from one set to a vertex in the other set.No edge connects two vertices within the same set.Examples:Input: adj[][] = [[1], [0, 2], [1]]

#### Examples

##### Example 1

- **Output:**
```text
true
```
- **Explanation:** The vertices can be colored using two colors such that every pair of adjacent vertices has different colors.Input: adj[][] = [[3, 2], [2], [0, 1, 3], [0, 2]]Output: false Explanation: The vertices form a triangle, so it is not possible to color them using two colors without two adjacent vertices having the same color.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V + E)
- **Expected Auxiliary Space Complexity:** O(V)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-02 23:18:24
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
    private boolean bfs( int node,ArrayList<ArrayList<Integer>>adj,int[]vis){
        Queue<Integer>q=new ArrayDeque<>();
        q.offer(node);
        vis[node]=0;
        while(!q.isEmpty()){
            int cur=q.poll();
            for(int it:adj.get(cur)){
                if(vis[it]==-1){
                    vis[it]=1-vis[cur];
                    q.offer(it);
                }
                else if(vis[it]==vis[cur]){
                    return false;
                }
            }
        }
        return true;
    }
    
    public boolean isBipartite(ArrayList<ArrayList<Integer>>adj) {
        int V=adj.size();
        int[]vis=new int[V];
        Arrays.fill(vis,-1);
        for(int i=0;i<V;i++){
            if(vis[i]==-1){
                if(bfs(i,adj,vis)==false){
                    return false;
                }
            }
        }
        return true;
    }
}
```

*Generated on: 12/2/2026, 11:18:52 PM*