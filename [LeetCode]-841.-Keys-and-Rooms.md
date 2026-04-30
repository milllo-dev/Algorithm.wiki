## [LeetCode] 841. Keys and Rooms

### DFS + BFS
```java
class Solution {
    static boolean[] visited;

    public boolean canVisitAllRooms(List<List<Integer>> rooms) {
        visited = new boolean[rooms.size()];
        // dfs(rooms, 0);
        bfs(rooms, 0);

        for(boolean b : visited) {
            if(!b) return false;
        }

        return true;
    }

    private void dfs(List<List<Integer>> rooms, int vertex) {
        visited[vertex] = true;

        for(int next : rooms.get(vertex)) {
            if(!visited[next]) {
                dfs(rooms, next);
            }
        }
    }

    private void bfs(List<List<Integer>> rooms, int idx) {
        Deque<Integer> queue = new ArrayDeque<>();

        queue.offer(idx);
        visited[idx] = true;

        while(!queue.isEmpty()) {
            int v = queue.poll();

            for(int next : rooms.get(v)) {
                if(!visited[next]) {
                    queue.offer(next);
                    visited[next] = true;
                }
            }
        }
    }
}
```
