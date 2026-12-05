---
title: "Build your own graph database in Python"
description: "A graph database built from scratch in Python: nodes, edges, BFS and DFS traversal, shortest paths, pattern matching and a Cypher-like query language."
---

# PyGraphDB: Build your own graph database in Python

Draw your friends' names on a whiteboard and join everyone who knows each
other with a line, and you have made a graph. PyGraphDB is a small graph
database that stores data the same way, as dots (nodes) and the lines
between them (edges), and lets you ask questions by following the lines.

## What You'll Learn

- How to store nodes (the dots) and edges (the lines that join them)
- How to traverse a graph, which means walking through it one edge at a time
- How to find the shortest path between two nodes
- How to search for nodes and edges that match a pattern
- How to save your graph to a file and load it back
- How to write queries (questions) in a language like Neo4j's Cypher

## Where to Start

1. Build one yourself first: the [step-by-step tutorial](tutorial.md) has
   you write a tiny graph database, with friendships, a shortest-path search
   and friend suggestions, in about 70 lines of plain Python.
2. Then read [Nodes](concepts/nodes.md), the first concept page, to see
   how PyGraphDB does it.
3. Follow the menu in order. Each page ends with a "What's Next" link to
   the next one.

## Install

You need Python 3.14 or newer. Install PyGraphDB with pip, Python's package
installer:

```bash
pip install fromscratch-pygraphdb
```

Then try it in Python:

```python
from pygraphdb import Graph, shortest_path

g = Graph()
for name in ["Alice", "Bob", "Charlie"]:
    g.add_node(name, label="Person")
g.add_edge("e1", "Alice", "Bob", rel_type="KNOWS")
g.add_edge("e2", "Bob", "Charlie", rel_type="KNOWS")
print([n.node_id for n in shortest_path(g, "Alice", "Charlie")])
```

Output:

```
['Alice', 'Bob', 'Charlie']
```

Or get the whole series at once with `pip install fromscratch-pystack`. To
read the code or run the tests, clone it from
[GitHub](https://github.com/robcox2910/pygraphdb) and install
[uv](https://docs.astral.sh/uv/getting-started/installation/), a tool that
installs and runs Python projects.

## Why Not Just Use a List?

You *could* keep a list of friends:
```
Alice's friends: Bob, Charlie
Bob's friends: Alice, Diana
```

But what if you want to know: "Who are Alice's friends' friends?" With a list, you'd have to jump around and search. With a graph, you just follow the lines!

## Real-World Graph Databases

Lots of everyday apps solve problems that are really graph problems, and graphs are a great way to model them:
- **Friend suggestions**: "People You May Know" follows friend-of-friend connections
- **Route finding**: a maps app finds the shortest route between two places
- **Recommendations**: "Because you watched X" follows similarity connections

Real graph databases, like Neo4j, are built to store and search exactly this kind of data.

## Our Building Blocks

| Concept | Real-World Analogy | What It Does |
|------|---------------|----------------|
| [Nodes](concepts/nodes.md) | People at a party | The things you store, with a label and properties |
| [Edges](concepts/edges.md) | Friendships and handshakes | Directed connections between nodes |
| [Traversal](concepts/traversal.md) | Exploring a maze | Breadth-first (BFS) and depth-first (DFS) search |
| [Pathfinding](concepts/pathfinding.md) | GPS directions | The shortest path, and every path |
| [Pattern Matching](concepts/matching.md) | Finding friends who like pizza | Searching by label, type and properties |
| [Persistence](concepts/persistence.md) | Saving a video game | Saving to a JSON file safely, and loading it back |
| [Queries](concepts/queries.md) | Asking your whiteboard questions | A small Cypher-like query language |

This project is part of the [From scratch in Python](https://robcox2910.github.io/) series.
