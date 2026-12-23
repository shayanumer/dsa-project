# Path Finder Project Explanation

## Project overview

Path Finder is an interactive visualizer for graph-search algorithms. It represents a board as a grid, lets users add walls and weighted cells, and shows how different algorithms search for a route from a start cell to an end cell.

### DSA project submission

- **Submitted by:** Shayan Umer Muhammad Javed
- **Student ID:** BSE - 24S - 084

## Grid as a graph

The board is an implicit graph:

- Every open grid cell is a vertex.
- An edge connects open cells directly above, below, left, or right of one another.
- Walls block movement through a cell.
- Normal moves cost 1. Weighted cells cost 5 for algorithms that account for weights.

The graph is implicit because the program calculates a cell's neighbours when needed instead of storing a separate graph structure.

## Algorithms

### Breadth-First Search (BFS)

BFS explores cells in expanding layers using a queue. When every move has the same cost, it finds a path with the fewest moves. Its time complexity is **O(V + E)**, where `V` is the number of open cells and `E` is the number of connections between them.

BFS does not account for weighted-cell costs in this project.

### Depth-First Search (DFS)

DFS follows one route as far as it can before backtracking, using recursive traversal. It can find a route if one exists, but that route is not guaranteed to have the fewest moves or the lowest cost. Its time complexity is **O(V + E)**.

### Dijkstra's algorithm

Dijkstra's algorithm repeatedly expands the lowest-cost cell using a min-heap priority queue. It accounts for weighted cells and finds a minimum-cost route when move costs are non-negative. With the priority queue used here, its time complexity is **O((V + E) log V)**.

### A* search

A* uses a min-heap and prioritizes cells using their known route cost plus a heuristic estimate of the remaining distance. This project uses Manhattan distance, suitable for four-directional movement on the grid. It finds a minimum-cost route and often explores fewer cells than Dijkstra's algorithm. Its time complexity is **O((V + E) log V)**.

## Search playback

Each algorithm returns the cells it visited, the final path, and whether a path was found. The search result is computed first, and the interface reveals it over time. Playback controls let the user play, pause, step through, restart, or scrub the result with a timeline.

The comparison feature runs all four algorithms on the same board and displays explored cells, path length, path cost, and average run time.

## Interactive features

- Draw and erase walls, and move the start and end markers.
- Add weighted cells to compare unweighted and cost-aware search.
- Generate mazes and random boards.
- Adjust grid size and animation speed.
- Navigate and edit the board with keyboard controls.
- Save board and settings in browser storage.

## Testing

The project uses Node's built-in test runner. Tests cover the algorithms, priority queue, weighted paths, maze generation and reachability, saved-board validation, and algorithm comparisons. Run the tests with:

```bash
npm test
```
