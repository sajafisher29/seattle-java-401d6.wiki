A graph is a non-linear data structure that can be looked at as a collection of vertices (or nodes) potentially connected by line segments named edges.

# Terminology
* Vertex - A data object that can have zero or more adjacent vertices (also called a node)
* Edge - A connection between two nodes, referred to as (node1, node2)
* Neighbor - A node's adjacent nodes (connected via an edge)
* Degree - The number of edges connected to that vertex

# Directed vs Undirected

## Undirected Graphs
* A graph where each edge is undirected or bi-directional
* This means that the undirected graph does not move in any direction
* The connection is bi-directional

## Directed Graphs (Digraph)
* A graph where every edge is directed
* Unlike an undirected graph, a Digraph has direction
* Each node is directed at another node with a specific requirement of what node should be referenced next
* Has arrows pointing to specific nodes  
![Directed Graph](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-35/resources/assets/UndirectedGraph.PNG)

# Complete vs Connected vs Disconnected

## Complete Graphs
* Each node is connected to all other nodes

## Connected Graphs
* 