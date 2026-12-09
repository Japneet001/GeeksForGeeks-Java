## 01. Minimum Weight Cycle

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/minimum-weight-cycle/1)

### Problem Description

**Task:** Given an undirected and weighted graph represented by an adjacency list adj[][][], where adj[u] contains pairs [v, w] representing an edge between vertices u and v with weight w.Find the minimum weight cycle in the graph and return its total weight.Note: The graph is guaranteed to contain at least one cycle.Examples:Input: adj[][][] = [[[1, 2], [4, 3]], [[0, 2], [2, 2], [3, 1], [4, 1]], [[1, 2], [3, 4]], [[1, 1], [2, 4]], [[1, 1], [0, 3]]]Output: 6

#### Examples

##### Example 1

- **Output:**
```text
5
```
- **Explanation:** Minimum-weighted cycle is 1 - > 3 - > 4 - > 1 with a total weight of 5(1 + 2 + 2).

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(E * (V + E) log V)
- **Expected Auxiliary Space Complexity:** O(V + E)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-09 22:21:33
- **Status:** Correct
- **Marks:** 8

```java
class Solution {
    static class Node {
        int vertex;
        long dist;

        Node(int vertex, long dist) {
            this.vertex = vertex;
            this.dist = dist;
        }
    }

    public int findMinCycle(ArrayList<ArrayList<ArrayList<Integer>>> adj) {
        int n = adj.size();
        long ans = Long.MAX_VALUE;

        for (int u = 0; u < n; u++) {
            for (ArrayList<Integer> edge : adj.get(u)) {
                int v = edge.get(0);
                int w = edge.get(1);

                if (u >= v) continue;

                long[] dist = new long[n];
                Arrays.fill(dist, Long.MAX_VALUE);

                PriorityQueue<Node> pq = new PriorityQueue<>(
                    (a, b) -> Long.compare(a.dist, b.dist)
                );

                dist[u] = 0;
                pq.offer(new Node(u, 0));

                while (!pq.isEmpty()) {
                    Node cur = pq.poll();

                    int x = cur.vertex;
                    long d = cur.dist;

                    if (d != dist[x]) continue;
                    if (d + w >= ans) break;
                    if (x == v) break;

                    for (ArrayList<Integer> next : adj.get(x)) {
                        int y = next.get(0);
                        int wt = next.get(1);

                        if ((x == u && y == v && wt == w) ||
                            (x == v && y == u && wt == w)) {
                            continue;
                        }

                        long nd = d + wt;

                        if (nd < dist[y]) {
                            dist[y] = nd;
                            pq.offer(new Node(y, nd));
                        }
                    }
                }

                if (dist[v] != Long.MAX_VALUE) {
                    ans = Math.min(ans, dist[v] + w);
                }
            }
        }

        return (int) ans;
    }
}
```

*Generated on: 12/9/2026, 10:22:24 PM*