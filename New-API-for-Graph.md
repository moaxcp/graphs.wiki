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

How can properties be added? If these methods no longer return an element then properties will need to be added using the find methods first. One option is to allow the vertex and edge methods to take a map of properties.

```
graph.vertex("A", Map.of("color", "blue"));
```

The problem here is ordering. Graph properties are ordered with a LinkedHashMap so properties can be deterministic and create the same graphviz files. Using `Map.of()` may break that dependency.

```
graph.vertex("A", properties("color", "blue"));
```

May work for the fluent dsl.

Returning graph always will allow for a fluent api but it may also make it possible to create "persistent" graphs which are immutable. This would allow for GraphEvent to pass in the graph so each event subscription can get an immutable snapshot of the graph at that point in time.
