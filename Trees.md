## Common Terminology for Trees:
* Node - Individual item/data that makes up the data structure
* Root - First/top Node in a tree
* Left Child - The node positioned to the left of the root
* Right Child - The node positioned to the right of the root
* Edge - The link between two nodes
* Leaf - The node that does not contain either a left child or a right child node
* Height - Determined by the number of edges from the root to the bottom-most node

## Visual Example
![Example of Tree Structure](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-15/resources/images/BinaryTree1.PNG)

## Traversals
1) Depth First
2) Breadth First

### Depth First
* Traverses the depth(height) of the tree
* The biggest difference between the following three traversal strategies is when you are looking at the root node.

1) Preorder: Root, Left, Right
````
ALGORITHM PreOrder(root)
{
	OUTPUT <-- root.Value

    if root.LeftChild is not NULL
        PreOrder(root.LeftChild)

    if root.RightChild is not NULL
        PreOrder(root.RightChild)
}
````
````
ALGORITHM PreOrder(node)
// INPUT <-- root Node
// OUTPUT <-- preorder output of tree nodes

    OUTPUT <-- node.Value

    if node.LeftChild is not Null
        PreOrder(node.LeftChild)

    if node.RightChild is not NULL
        PreOrder(node.RightChild)
````
* When the first root is encountered the value of the root will be output to the console, the program will look for root.LeftChild and root.RightChild (these will be false and will end the execution of the method call), the root Node will 'pop' off the call stack, and the root will be assigned to the Node 'above' it. Subsequent roots will check for children depending on what has been run on it so far.

2) Inorder: Left, Root, Right
````
ALGORITHM InOrder(node)
// INPUT <-- root node
// OUTPUT <-- inorder output of tree nodes

    if node.LeftChild is not NULL
        InOrder(node.LeftChild)

    OUTPUT <-- node.Value

    if node.RightChild is not null
        InOrder(node.RightChild)
````
3) Postorder: Left, Right, Root
````
ALGORITHM PostOrder(node)
// INPUT <-- root node
// OUTPUT <-- postorder output of tree nodes

    if node.LeftChild is not NULL
        InOrder(node.LeftChild)

    if node.RightChild is not null
        InOrder(node.RightChild)

    OUTPUT <-- node.Value
````
* Recursion is the most common traversal strategy. Relies on the call stack to navigate back up the tree once at the end.

### Breadth First
* Iterates through the tree by going through each level of the tree node by node.
* Leverages a queue to traverse the width or breadth of the tree.
````
ALGORITHM BreadthFirst(root)
//INPUT <-- root node
// OUTPUT <-- front node of queue to console

    Queue breadth <-- new Queue()
	breadth.Enqueue(root)
		
	while breadth.Peek
	    Node front = breadth.Dequeue()
		OUTPUT <-- front.Value

		if front.LeftChild is not null
			breadth.Enqueue(front.LeftChild)

		if front.RightChild is not NULL
			breadth.Enqueue(front.RightChild)
````
## Binary Tree
* Contain no more than two children.
* No specific sorting order.
* Nodes can be added wherever space allows.

### Adding a node
* It doesn't matter where a new node is placed since there is no structure for where to put a node.
* Can fill all 'child' spots from the top down. This would leverage breadth first traversal by finding the first node without two child nodes and then inserting. Preference on filling left to right.
* If you would like to put the node in a certain location, reference the new node and its new parent node

### Big O
* Time: O(n) since there is no structure or organization. Worst case scenario is searching the entire tree for the specified value or the desired place to insert a new node.
* Space: O(w) 'w' being the largest width of the tree. Worst case scenario the queue will contain all of the nodes at the tree's widest point. A 'perfect' binary tree would have a maximum width of 2^(H-1) where 'H' is the height of the tree. The height can be calculated as lg(n).

## Binary Search Trees
* Type of tree with structure, organized so all values smaller than the root are placed to the left, all larger to the right.

### Searching a BST
* Searching is quick since you can compare the desired node to the root of the tree. Comparing these values will determine the direction to traverse. 
* Search with a while loop with a condition to keep it running until it hits a leaf. Should be able to find the desired node within the height of the tree (root to leaf).

### Big O
* Insertion and search is O(h) with the full 'height' of the tree being the worst case scenario.
* A balanced tree will have a height of lg(n). Worst case scenario of an unbalanced tree will have a height of n.
* Space: O(1) as the search does not allocate any additional space.