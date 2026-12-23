# Path Finder

Path Finder is an interactive graph-algorithm visualizer. Build a grid, add walls or weighted cells, and watch Breadth-First Search, Depth-First Search, Dijkstra's algorithm, and A* search for a route.

## DSA project submission

- **Submitted by:** Shayan Umer Muhammad Javed
- **Student ID:** BSE - 24S - 084
- **Project explanation:** [explaination.md](./explaination.md)

## Features

- Run BFS, DFS, Dijkstra's algorithm, or A* on a configurable grid.
- Draw and erase walls, move start/end markers, and add weighted cells.
- Generate mazes and compare the four algorithms on the same board.
- Play, pause, step through, and scrub the search animation.
- Use keyboard controls, light/dark themes, and saved board settings.

## Algorithms at a glance

| Algorithm | Main data structure | What it finds |
| --- | --- | --- |
| BFS | Queue | Fewest moves when all moves have equal cost |
| DFS | Recursive traversal | A route, not necessarily the shortest |
| Dijkstra's | Min-heap priority queue | Lowest-cost route, including weighted cells |
| A* | Min-heap and Manhattan-distance heuristic | Lowest-cost route, usually exploring fewer cells |

For a fuller description of the graph model, algorithms, and playback, see [explaination.md](./explaination.md).

## Run locally

Requires Node.js 18 or newer.

```bash
npm ci
npm run dev
```

Open the localhost URL printed by Vite (usually http://localhost:5173).

## Other commands

```bash
npm test       # Run the test suite
npm run build  # Create a production build in dist/
npm run preview
```

## Keyboard controls

Focus the board, then use:

| Key | Action |
| --- | --- |
| Arrow keys | Move the cursor |
| Space / Enter | Draw or erase |
| Shift + arrows | Draw while moving |
| S / E | Place the start / end marker |
| Delete | Erase the cell under the cursor |

## Attribution

This student submission is based on the Path Finder project by [Mayank Dubey](https://github.com/mayank-d-tech/Path Finder). The original author's attribution and license notice are retained in the app and [LICENSE](./LICENSE).
