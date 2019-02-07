# Graphs
There are two basic rules in graphs. There are vertex (nodes) and edges. In theory every thing else is allowed, however, you will need to make rules to be able to program this out.

If you specify that you can only go one way along an edge that is called a Directed Edge. If nothing is specified it is Non-Directed Edge. Sometimes you will gain a lot by defining a "cost" to traversing an edge, and this is called Weight. Most graphs in interviewed will not be weighted because it adds lots of complexity, however, graphs in the real worlds are almost always weighted.

Loops are edges that traverse to the same node. More accurately these are called Self Loops. Cycles are similar to loops, however, it is many edges that traverse to different vertex and return to one previously visited. Cycles can easily be infinite traversals, however, there are techniques for tracking edges that can prevent this.

Degree (In and Out): This is the number of edges that connect, and how, to a vertex. So if a vertex has two directed edges going to different vertex, and one vertex has a directed edge to the source vertex you will have a In Degree: 1, and Out Degree: 2.

Islands are vertex that are completely connectionless. :( They are still a part of the graph.

Two main ways to implement this concept. Adjacency Matrix and Adjacency List.
Graphs are extremely common with Social Media, Maps, Network, Natural Language Processing (like Alexa). They can be thought of as 2D Arrays, however, are quite difficult to manage that way. Linear Algebra can help manipulate these things. Other things to remember is Complete graphs, and Connected graphs. Complete is when you can go from any vertex to any other vertex in one step. Connected graphs are when any vertex is able to traverse on an edge to another vertex.

Adjacency Lists combine hashmaps and linked list. Keys could be the name of each vertex, and the values are the neighbors of that vertex. This is the most common way to implement a graph. It is easy to code and maintain, however, you are NOT able to use linear algebra. So it will often be transformed if that is needed.

How do you search for a value in a graph.
You are given two nodes, the start and the end. They are both in the graph. The
[Breadth First](https://en.wikipedia.org/wiki/Breadth-first_search) => [Dijkstra's Algorithm](https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm) (Best if weighted) => [A*](https://en.wikipedia.org/wiki/A*_search_algorithm)
These progress from using a queue, to using a priority queue (think ER), and finally adding a guess (heuristic) algorithm which guesses how close you are to the end vertex.

> Neighbors are nodes that can be reached via 1 edge

### Resources
- [Graphs](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-30/resources/graphs.html)