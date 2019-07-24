= Grab dependencies from nexus

== gradle

== maven

= Graph

The Graph class represents a property graph. It currently has 2 core implementations: `UndirectedGraph` and `DirectedGraph`. A graph can be created using constructors.

```
var undirected= new UndirectedGraph<String>();
var directed = new DirectedGraph<String>();
```

The generic parameter represents all identifier in the graph. `undirected` and `directed` have an optional id that must be a string. The id can be passed into the constructor or set by calling the `id` method.

```
var undirected = new UndirectedGraph<String>("undirected");
directed.id("directed");
```

All vertices require and id. Vertices are created using the `vertex` methods on the `Graph` object.

```
directed.vertex("A");
directed.vertex("B");
```

The methods in `Graph` allow chaining which may help write cleaner code. The above graph can be created with method chaining.

```
directed.vertex("A").vertex("B");
```