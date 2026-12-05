---
title: "Shortest paths in a graph with BFS"
description: "How breadth-first search finds the shortest path between two nodes, and how to list every path, explained with GPS directions."
---

# Pathfinding -- GPS Directions

## The Analogy

When you type an address into a maps app, it works out a **route** from where you are to where you want to go. Our pathfinding algorithm finds the **shortest route** through a graph!

Instead of streets and intersections, we have nodes and edges. Instead of distance in kilometres, we count the number of edges (hops) between nodes.

## How It Works

We use BFS (breadth-first search) to find the shortest path. Why? Because BFS explores nodes layer by layer:
- First, all nodes 1 hop away
- Then, all nodes 2 hops away
- Then 3 hops, and so on...

The first time BFS reaches your destination, it **guarantees** that's the shortest path!

## Code Example

```python
from pygraphdb import Graph, shortest_path

g = Graph()
for city in ["London", "Paris", "Berlin", "Rome", "Madrid"]:
    g.add_node(city, label="City")

g.add_edge("e1", "London", "Paris", rel_type="TRAIN")
g.add_edge("e2", "Paris", "Berlin", rel_type="TRAIN")
g.add_edge("e3", "Berlin", "Rome", rel_type="TRAIN")
g.add_edge("e4", "London", "Madrid", rel_type="FLIGHT")
g.add_edge("e5", "Madrid", "Rome", rel_type="FLIGHT")

# Shortest path from London to Rome
path = shortest_path(g, "London", "Rome")
print([city.node_id for city in path])
```

Output:

```
['London', 'Madrid', 'Rome']
```

That's 2 hops, not 3 via Paris and Berlin.

## Finding ALL Paths

Sometimes you don't just want the shortest route -- you want to see all options! The `all_paths` function finds every possible path:

```python
from pygraphdb import all_paths

# Carrying on from above, with the same graph g
paths = all_paths(g, "London", "Rome")
for path in paths:
    print(" -> ".join(city.node_id for city in path))
```

Output:

```
London -> Paris -> Berlin -> Rome
London -> Madrid -> Rome
```

## What's Next

Head to [Pattern Matching](matching.md) to find every node or edge that
fits a description.
