---
title: "Build your own graph database in Python, step by step"
description: "A hands-on tutorial: build a tiny graph database in about 70 lines of plain Python, with labelled nodes, typed relationships, an address book for every node, breadth-first search for the shortest path and friend suggestions."
---

# Build your own graph database, step by step

In this tutorial you'll write a tiny graph database from nothing, in about
70 lines of plain Python. No libraries, nothing to install: just Python
3.10 or newer and a text editor.

Remember the whiteboard from the [home page](index.md). Everyone in your
year is a name on the board, and you draw an arrow from one name to
another when they're friends. By the end you'll have a program that keeps
that whiteboard for you. It can tell you who Alice's friends are, who
likes pizza, how many handshakes it takes to get from Alice to someone
she's never met, and who she might like to meet next. PyGraphDB, the full
project these docs describe, is the grown-up version of what you're about
to write.

Make a new file called `tiny_graph.py` and build it up as you go.

## Step 1: Nodes Are People at a Party

A node is one dot on the whiteboard. Like a guest at a party, each one
has a wristband number so you can tell it apart from the rest (its ID), a
name tag saying what kind of thing it is (its label, such as `Person` or
`Food`), and a fact sheet with whatever details you want to keep (its
properties, such as an age).

The graph keeps its nodes in a dictionary, keyed by ID. It also has an
empty list for the arrows and two empty address books for each node,
which you'll fill in during step 2. And because a database should be able
to answer questions, there's a `find` method that picks out every node
with a given label and matching properties.

```python
from collections import Counter, deque


class Graph:
    """A tiny graph database: labelled nodes, typed arrows and an address book per node."""

    def __init__(self):
        self.nodes = {}  # node id -> {"label": ..., "properties": {...}}
        self.edges = []  # every arrow as (source, rel_type, target)
        self.outgoing = {}  # node id -> [(rel_type, target), ...]
        self.incoming = {}  # node id -> [(rel_type, source), ...]

    def add_node(self, node_id, label, **properties):
        """Add a node with a label and any properties you like."""
        if node_id in self.nodes:
            raise ValueError(f"There is already a node called {node_id}")
        self.nodes[node_id] = {"label": label, "properties": properties}
        self.outgoing[node_id] = []
        self.incoming[node_id] = []

    def find(self, label, **properties):
        """Return the IDs of nodes with this label whose properties all match."""
        return [
            node_id
            for node_id, node in self.nodes.items()
            if node["label"] == label
            and all(node["properties"].get(key) == value for key, value in properties.items())
        ]
```

The `**properties` part lets you pass any properties you like by name,
such as `age=13`, and Python gathers them into a dictionary for you.

Try it:

```python
school = Graph()
school.add_node("Alice", "Person", age=13)
school.add_node("Bob", "Person", age=14)
school.add_node("Charlie", "Person", age=13)
school.add_node("Pizza", "Food")
print(school.nodes["Alice"])
print(school.find("Person", age=13))
print(school.find("Food"))
```

```text
{'label': 'Person', 'properties': {'age': 13}}
['Alice', 'Charlie']
['Pizza']
```

Alice and Charlie are both 13. Pizza is a node too, with the label `Food`
and no properties at all. Anything you want to draw on the whiteboard can
be a node.

## Step 2: Edges Are Arrows, Written in Two Address Books

An edge is a line between two nodes. Ours are arrows: they go from one
node (the source) to another (the target), and each has a type saying
what kind of connection it is, such as `FRIENDS_WITH` or `LIKES`. Neo4j,
a popular graph database, calls these relationships.

An arrow only points one way. Alice liking pizza doesn't mean pizza likes
Alice! So when two people are friends with each other, you draw two
arrows, one each way.

You could keep the arrows in one long list and,
to find Alice's friends, read the whole list looking for arrows that start
at Alice. That works, but it gets slower as the school gets bigger: with
ten thousand friendships you'd read ten thousand arrows just to find
Alice's two friends.

So every node gets its own address book instead. When you draw an arrow,
`add_edge` writes it in the source's book of outgoing arrows and in the
target's book of incoming arrows. Finding Alice's friends then means
opening Alice's book and nothing else, however big the school grows.
Add this method:

<!-- fmt:off -->
```python
    def add_edge(self, source, rel_type, target):
        """Draw an arrow from source to target and write it in both address books."""
        for node_id in (source, target):
            if node_id not in self.nodes:
                raise KeyError(f"There is no node called {node_id}")
        self.edges.append((source, rel_type, target))
        self.outgoing[source].append((rel_type, target))
        self.incoming[target].append((rel_type, source))
```
<!-- fmt:on -->

Try it:

```python
school.add_edge("Alice", "FRIENDS_WITH", "Bob")
school.add_edge("Bob", "FRIENDS_WITH", "Alice")
school.add_edge("Alice", "LIKES", "Pizza")
school.add_edge("Charlie", "LIKES", "Pizza")
print(len(school.edges))
print(school.outgoing["Alice"])
print(school.incoming["Pizza"])
```

```text
4
[('FRIENDS_WITH', 'Bob'), ('LIKES', 'Pizza')]
[('LIKES', 'Alice'), ('LIKES', 'Charlie')]
```

There are 4 arrows in the big list. Alice's outgoing book holds just her
two, and Pizza's incoming book says who points at it.

## Step 3: Who's Next Door?

The nodes one arrow away from a node are its neighbours. With the address
books in place, `neighbours` is short: open the right book (outgoing or
incoming), and keep the entries whose type matches. Leave out the type
and you get every neighbour. Add this method:

<!-- fmt:off -->
```python
    def neighbours(self, node_id, rel_type=None, direction="out"):
        """Return the nodes one arrow away, read straight from the address book."""
        book = self.outgoing if direction == "out" else self.incoming
        return [other for kind, other in book[node_id] if rel_type in (None, kind)]
```
<!-- fmt:on -->

Try it:

```python
print(school.neighbours("Alice"))
print(school.neighbours("Alice", "FRIENDS_WITH"))
print(school.neighbours("Pizza", "LIKES", direction="in"))
```

```text
['Bob', 'Pizza']
['Bob']
['Alice', 'Charlie']
```

Alice points at Bob (a friend) and at Pizza (something she likes). Ask
only for `FRIENDS_WITH` and Pizza drops out. And looking at Pizza's
incoming `LIKES` arrows answers "who likes pizza?" without reading the
rest of the graph.

Neighbours come back in the order their arrows were drawn, so you get the
same answer every time you run the program.

## Step 4: How Many Handshakes From Alice to Fatima?

Alice doesn't know Fatima, but maybe Alice knows someone who knows someone
who knows Fatima. The shortest chain of friends between two people is the
shortest path between their nodes, and you can find it with breadth-first
search (BFS).

BFS works like ripples spreading out from a stone dropped in a pond. It
starts at Alice, then visits everyone one handshake away, then everyone
two handshakes away, and so on. Because it finishes each ring before
starting the next one, the first time it reaches Fatima it must have
taken the fewest handshakes possible.

It needs two things. A queue (Python's `deque`) holds the people waiting
to be visited, in the order they were found. A dictionary called
`came_from` remembers, for every person reached so far, who led to them.
That stops BFS visiting anyone twice, and once it reaches Fatima it can
walk back along `came_from` to Alice to rebuild the path. Add this
method:

<!-- fmt:off -->
```python
    def shortest_path(self, start, goal, rel_type=None):
        """Return the path with the fewest hops from start to goal, or None."""
        came_from = {start: None}
        queue = deque([start])
        while queue:
            node_id = queue.popleft()
            if node_id == goal:
                path = []
                while node_id is not None:
                    path.append(node_id)
                    node_id = came_from[node_id]
                return path[::-1]
            for other in self.neighbours(node_id, rel_type):
                if other not in came_from:
                    came_from[other] = node_id
                    queue.append(other)
        return None
```
<!-- fmt:on -->

Try it. First, give the school a few more people and friendships, and let
Ethan like pizza too:

```python
for name, age in [("Diana", 12), ("Ethan", 12), ("Fatima", 14)]:
    school.add_node(name, "Person", age=age)
pairs = [
    ("Alice", "Charlie"), ("Bob", "Diana"), ("Charlie", "Diana"),
    ("Diana", "Ethan"), ("Ethan", "Fatima"),
]
for one, other in pairs:
    school.add_edge(one, "FRIENDS_WITH", other)
    school.add_edge(other, "FRIENDS_WITH", one)
school.add_edge("Ethan", "LIKES", "Pizza")
path = school.shortest_path("Alice", "Fatima", "FRIENDS_WITH")
print(path, len(path) - 1)
print(school.shortest_path("Fatima", "Pizza"))
print(school.shortest_path("Fatima", "Pizza", "FRIENDS_WITH"))
```

```text
['Alice', 'Bob', 'Diana', 'Ethan', 'Fatima'] 4
['Fatima', 'Ethan', 'Pizza']
None
```

Alice to Fatima takes 4 handshakes, through Bob, Diana and Ethan. When
you don't pass a type, BFS follows any arrow, so it can get from Fatima to
Pizza through Ethan, who likes it. Ask for friendships only and you get
`None`, because no `FRIENDS_WITH` arrow points at Pizza.

## Step 5: People You Might Know

Social networks often suggest new friends by looking at your friends' friends.
If two of your friends both know Diana, you probably should too.

`recommend` works the same way. It collects every friend of each of your
friends, skipping you and anyone you're already friends with, and counts
how many times each name turns up. That count is the number of friends
you have in common. A `Counter` does the counting, and the results come
back sorted with the most friends in common first, then by name, so ties
always come out in the same order. Add this method:

<!-- fmt:off -->
```python
    def recommend(self, person):
        """Suggest friends of friends, the ones with most friends in common first."""
        friends = set(self.neighbours(person, "FRIENDS_WITH"))
        in_common = Counter(
            suggestion
            for friend in friends
            for suggestion in self.neighbours(friend, "FRIENDS_WITH")
            if suggestion != person and suggestion not in friends
        )
        return sorted(in_common.items(), key=lambda item: (-item[1], item[0]))
```
<!-- fmt:on -->

Try it:

```python
print(school.recommend("Alice"))
print(school.recommend("Fatima"))
```

```text
[('Diana', 2)]
[('Diana', 1)]
```

Bob and Charlie are both friends with Diana, so she's top of Alice's list
with 2 friends in common. Fatima only knows Ethan, and Ethan's only other
friend is Diana.

## The Whole Program

Here's everything together, with a demo at the bottom that builds the
whole school (George has just arrived and hasn't made any friends yet),
asks some questions, finds a few handshake chains and suggests some
friends. Save it as `tiny_graph.py` and run `python tiny_graph.py`:

<!-- tutorial:program:start -->
```python
from collections import Counter, deque


class Graph:
    """A tiny graph database: labelled nodes, typed arrows and an address book per node."""

    def __init__(self):
        self.nodes = {}  # node id -> {"label": ..., "properties": {...}}
        self.edges = []  # every arrow as (source, rel_type, target)
        self.outgoing = {}  # node id -> [(rel_type, target), ...]
        self.incoming = {}  # node id -> [(rel_type, source), ...]

    def add_node(self, node_id, label, **properties):
        """Add a node with a label and any properties you like."""
        if node_id in self.nodes:
            raise ValueError(f"There is already a node called {node_id}")
        self.nodes[node_id] = {"label": label, "properties": properties}
        self.outgoing[node_id] = []
        self.incoming[node_id] = []

    def find(self, label, **properties):
        """Return the IDs of nodes with this label whose properties all match."""
        return [
            node_id
            for node_id, node in self.nodes.items()
            if node["label"] == label
            and all(node["properties"].get(key) == value for key, value in properties.items())
        ]

    def add_edge(self, source, rel_type, target):
        """Draw an arrow from source to target and write it in both address books."""
        for node_id in (source, target):
            if node_id not in self.nodes:
                raise KeyError(f"There is no node called {node_id}")
        self.edges.append((source, rel_type, target))
        self.outgoing[source].append((rel_type, target))
        self.incoming[target].append((rel_type, source))

    def neighbours(self, node_id, rel_type=None, direction="out"):
        """Return the nodes one arrow away, read straight from the address book."""
        book = self.outgoing if direction == "out" else self.incoming
        return [other for kind, other in book[node_id] if rel_type in (None, kind)]

    def shortest_path(self, start, goal, rel_type=None):
        """Return the path with the fewest hops from start to goal, or None."""
        came_from = {start: None}
        queue = deque([start])
        while queue:
            node_id = queue.popleft()
            if node_id == goal:
                path = []
                while node_id is not None:
                    path.append(node_id)
                    node_id = came_from[node_id]
                return path[::-1]
            for other in self.neighbours(node_id, rel_type):
                if other not in came_from:
                    came_from[other] = node_id
                    queue.append(other)
        return None

    def recommend(self, person):
        """Suggest friends of friends, the ones with most friends in common first."""
        friends = set(self.neighbours(person, "FRIENDS_WITH"))
        in_common = Counter(
            suggestion
            for friend in friends
            for suggestion in self.neighbours(friend, "FRIENDS_WITH")
            if suggestion != person and suggestion not in friends
        )
        return sorted(in_common.items(), key=lambda item: (-item[1], item[0]))




if __name__ == "__main__":
    school = Graph()
    ages = {"Alice": 13, "Bob": 14, "Charlie": 13, "Diana": 12}
    ages |= {"Ethan": 12, "Fatima": 14, "George": 12}
    for name, age in ages.items():
        school.add_node(name, "Person", age=age)
    school.add_node("Pizza", "Food")
    school.add_node("Tacos", "Food")

    friendships = [
        ("Alice", "Bob"), ("Alice", "Charlie"), ("Bob", "Diana"),
        ("Charlie", "Diana"), ("Diana", "Ethan"), ("Ethan", "Fatima"),
    ]
    for one, other in friendships:
        school.add_edge(one, "FRIENDS_WITH", other)
        school.add_edge(other, "FRIENDS_WITH", one)
    likes = [("Alice", "Pizza"), ("Charlie", "Pizza"), ("Diana", "Tacos"), ("Ethan", "Pizza")]
    for person, food in likes:
        school.add_edge(person, "LIKES", food)
    print(len(school.nodes), "nodes and", len(school.edges), "edges")

    print("Alice's friends:", school.neighbours("Alice", "FRIENDS_WITH"))
    pizza_fans = school.neighbours("Pizza", "LIKES", direction="in")
    print("Pizza fans:", pizza_fans)
    print("Aged 13 and likes pizza:", [p for p in school.find("Person", age=13) if p in pizza_fans])

    for start, goal in [("Alice", "Fatima"), ("Bob", "Charlie"), ("Alice", "George")]:
        path = school.shortest_path(start, goal, "FRIENDS_WITH")
        if path is None:
            print(f"{start} to {goal}: no chain of friends")
        else:
            print(f"{start} to {goal}:", " -> ".join(path), f"({len(path) - 1} handshakes)")

    for person in ["Alice", "Ethan", "George"]:
        print(f"Suggested friends for {person}:", school.recommend(person))
```
<!-- tutorial:program:end -->

<!-- tutorial:output:start -->
```text
9 nodes and 16 edges
Alice's friends: ['Bob', 'Charlie']
Pizza fans: ['Alice', 'Charlie', 'Ethan']
Aged 13 and likes pizza: ['Alice', 'Charlie']
Alice to Fatima: Alice -> Bob -> Diana -> Ethan -> Fatima (4 handshakes)
Bob to Charlie: Bob -> Alice -> Charlie (2 handshakes)
Alice to George: no chain of friends
Suggested friends for Alice: [('Diana', 2)]
Suggested friends for Ethan: [('Bob', 1), ('Charlie', 1)]
Suggested friends for George: []
```
<!-- tutorial:output:end -->

Apart from `find`, which looks at every node, each question was answered
by opening an address book or by following arrows out from one person.
None of them read through the big list of edges. George has no friends yet, so there's no chain to him and nobody
to suggest.

## Make It Better

Your graph database works, but it has some gaps. It forgets everything
when the program ends, you can't take an arrow away, and you have to
write Python to ask it things. PyGraphDB shows one way to fill each gap:

- Give arrows their own IDs and properties, such as when two people
  became friends, and let them be removed again. Removing an edge has to
  cross it out of both address books, or they'd disagree. See
  [edges](concepts/edges.md).
- Walk the graph in a different order. Depth-first search follows one
  trail as far as it goes before backtracking, which is handy for
  exploring every possibility. See [traversal](concepts/traversal.md).
- Find every route between two nodes, as well as the shortest one. See
  [pathfinding](concepts/pathfinding.md).
- Search for edges as well as nodes, by type or by where they start. See
  [pattern matching](concepts/matching.md).
- Ask questions in a language instead of Python. PyGraphDB has a small
  version of Cypher, the query language that Neo4j uses, so you can write
  `MATCH (n:Person)-[:KNOWS]->(m) WHERE n.name = "Alice" RETURN m`. See
  [queries](concepts/queries.md).
- Save the graph to a JSON file and load it back, writing to a temporary
  file first so a crash halfway through can't leave you with half a
  file. See [persistence](concepts/persistence.md).

Or install PyGraphDB and compare it with yours: `pip install fromscratch-pygraphdb`.

<!-- series:next-tutorial:start -->
## What's Next

Want to go deeper? The [PyGraphDB docs](index.md) explain every idea from this tutorial in more detail and show what the full project can do.

Next tutorial: [PyTSDB](https://robcox2910.github.io/pytsdb/tutorial/): you'll build a weather logbook that finds readings between two times, boils each hour down to a summary and forgets old ones.

Or pick any other tutorial from the [Build It Yourself](https://robcox2910.github.io/tutorials/) page. Each one stands on its own, so you can start wherever you like.
<!-- series:next-tutorial:end -->
