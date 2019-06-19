Right now:

```
graph.vertex("A");
graph.edge("A", "B");
```

To make this fluent instead of returning a vertex or edge these methods need to return the graph.

```
graph.vertex("A").edge("A", "B");
```

`findVertex` and `findEdge` will still return an Optional for the element so the methods for Vertex and Edge are still visible.

# Properties

How can properties be added?
