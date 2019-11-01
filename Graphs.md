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
![Undirected Graph](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-35/resources/assets/UndirectedGraph.PNG)

## Directed Graphs (Digraph)
* A graph where every edge is directed
* Unlike an undirected graph, a Digraph has direction
* Each node is directed at another node with a specific requirement of what node should be referenced next
* Has arrows pointing to specific nodes  
![Directed Graph](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-35/resources/assets/DirectedGraph.PNG)

# Complete vs Connected vs Disconnected

## Complete Graphs
* Each node is connected to all other nodes  
![Complete Graph](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-35/resources/assets/CompleteGraph.PNG)

## Connected Graphs
* All of vertices/nodes have at least one edge
* A Tree is a form of a connected graph  
![Connected Graph](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-35/resources/assets/ConnectedGraph.PNG)

## Disconnected Graphs
* Some vertices may not have edges
* It is possible to have standalone nodes or edges, these are known as islands  
![Disconnected Graph](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-35/resources/assets/DisconnectedGraph.PNG)

# Acyclic vs Cyclic
* Cycle: 
    * path of a positive length that starts and ends at the same vertex
    * when a node can be traversed and potentially end up back at itself  

## Cyclic Graphs
* Directed graph with cycles  
![Examples of Cyclic Graphs](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-35/resources/assets/cyclic.PNG)

## Acyclic Graphs
* Directed graph without cycles  
* A directed acyclic graph is also called a DAG, can be represented as a tree
![Examples of Acyclic Graphs](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-35/resources/assets/threeAcyclic.png)

# Graph Representation
1. Adjacency Matrix
2. Adjacency List

## Adjacency Matrix
* Represented through a 2-dimensional array. 
* n vertices = n x n Boolean matrix
* Each Row and column represents each vertex of the data structure
* Elements of both the column and the row must add up:
    * 1 if there is an edge that connects the two
    * zero if there isn’t a connection
* Sparse graph -> very few connections
* Dense graph -> many connections
* Undirected graphs will always be symmetric
* Directed graphs will not always be symmetric
* In the example below:
    * Vertex A connects to both Vertex D and Vertex C -> place a 1 in the position of (a,c) and (a,d)
    * Follow the same pattern for the other vertex’s and where they are connected
    * Place a 0 where there is not an edge/connection between the vertex’s  

![Undirected Graph](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-35/resources/assets/UndirectedGraph.PNG)  
will create an adjacency matrix of:  
![Adjacency Matrix](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-35/resources/assets/AdjMatrix.PNG)

## Adjacency List
* Most common way to represent graphs
* Collection of linked lists or array that lists all of the other vertices that are connected
* Make it easy to view if one vertices connects to another
* Only place the vertices that are connected in the list
* If there is no connection between the vertices, they are not listed
* The visual is depicting a Linked List or could be made an array of arrays
* Each index/node (depending on array/linkedlist) will be a vertex within the graph
* Add an edge -> find the appropriate vertices in the data structure and add it to the appropriate location
* In the example below:
    * Vertex A has an edge to both Vertex C and Vertex D -> place both Vertex C and Vertex D in the adjacency list  
      
![Undirected Graph](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-35/resources/assets/UndirectedGraph.PNG)  
will create an adjacency list of:  
![Adjacency List](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-35/resources/assets/AdjList.PNG)  

# Weighted Graphs
* Graph with numbers assigned to its edges
* When representing a weighted graph in a matrix:
    * Set the element in 2D array to represent the actual weight between the two paths
    * If no connection between the two vertices -> put a 0 (some people use the infinity sign instead)  

![Weighted Graph](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-35/resources/assets/weightGraph.PNG)  
will create a weight matrix of:  
![Weight Matrix](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-35/resources/assets/weightMatrix.PNG)  
and an adjacency list including both the weight and name of the adjacent vertex:  
![Adjacency List](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-35/resources/assets/weightList.PNG)  

# Traversals
## Breadth First
* Start at a specific vertex/node specified when calling BreadthFirst() 
* Similar to traversing a tree, with the exception that graphs can have cycles
* When a graph to be traversed has cycles -> possibility to be in an infinite loop -> would be bad
* To prevent possibility of infinite loop -> flag that specifies vertex has been visited
* Set flag from false to true at visit
* Breadth first traversal: visit all the nodes that are closest to the root as possible. From there traverse outwards, level by level, until all the vertices/nodes have been visited
* If there are any disconnected nodes (islands) with the graph data structure, they will not be traversed
* Breadth-first only outputs the nodes that are connected in some relation to the root passed in
* Breadth first traversal algorithm:
    1. Enqueue the declared start node (root) into the Queue
    2. Create a loop that will run while the node still has nodes present
    3. Dequeue the first node from the queue
    4. If the Dequeue‘d node has unvisited child nodes, mark the unvisited children as visited and re-insert them back into the queue  
* Visual below shows levels in which the nodes will be added to the queue
    * Root node is A, it will look the nodes that are only 1 away from the root: C,E, & B
    * Next it will look at the nodes that are 2 away from the root: F, G, & D
    * Follow this pattern until reaches the end of the graph and all nodes have been visited  

![Breadth First Traversal](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-35/resources/assets/BreadthFirst.PNG)  

* Breadth First Traversal code:
    1. Declare starting node (or root) is Node A
    2. Enqueue the root
    3. Enter a while loop. Want loop to run until there are no more nodes in queue
    4. Once in while loop, Dequeue front node and check for children
    5. If children exist mark each one as visited 
        * By marking each child node as visited, won’t accidentally push  into an infinite loop if the graph is cyclic
        * Place any children that have not yet been visited into the queue
    6. Process will continue until queue is empty
    7. Once while loop breaks, return the order list
        * Order list will contain, in order, of all the nodes traversed  

````
public List<Node> BreadthFirst(Node root)
{
    List<Node> order = new List<Node>();
    Queue<Node> breadth = new Queue<Node>();
    breadth.Enqueue(root);

    while (breadth.TryPeek(out root))
    {
        Node front = breadth.Dequeue();
        order.Add(front);

        foreach (Node child in front.Children)
        {
            if(!child.Visited)
            {
                child.Visited = true;
                breadth.Enqueue(child);
            }
        }
    }

    return order;
}
````  

## Depth First
* Different approach using a Stack
* The algorithm for a depth first traversal is as follows:
    1. Push root node into the stack
    2. Start while loop while the stack is not empty
    3. Peek at top node in the stack
    4. If top node has unvisited children, mark top node as visited, and Push any unvisited children back into stack
    5. If top node does not have any unvisited children, Pop node off the stack
    6. Repeat until stack is empty  

Example:
![Depth First Traversal](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-35/resources/assets/Depth1.PNG)  

1. Look at the root. Look at all of (root) Node A’s children (Node B and Node D). Since Node B is first, notice it has not been visited, Push it into the stack.
2. Before looking at rest of Node A’s children, look at children of Node B. Start visiting children that haven’t yet been visited.
3. Node C then gets Pushed into the stack.
4. By Node G, the data structure is:  

![Depth First Traversal In Action 1](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-35/resources/assets/Depth2.PNG)  

5. Moving back up the graph, Pop off stack until reaching a child node that has not been visited. In this example it is Node D, since it is connected to Node B.
6. The algorithm keeps running and hits Node E:  

![Depth First Traversal In Action 2](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-35/resources/assets/depthTrav3.PNG)  

7. Node D has 3 children. Node E has been visited, so move onto Node H:  

![Depth First Traversal In Action 3](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-35/resources/assets/depthTrav4.PNG)  

8. Node H has a child, wrap up the traversal by visiting Node F:  

![Depth First Traversal In Action 4](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-35/resources/assets/depthTrav5.PNG =250x)  

9. Node F gets popped off the stack since it has no children.
10. All three children of Node D have been visited so it also gets Popped off the stack.
11. Finally, Node A gets popped off the stack to complete the algorithm.

# Real World Uses
GPS and Mapping, Driving Directions, Social Networks, Airline Traffic, Netflix uses graphs for suggestions of products