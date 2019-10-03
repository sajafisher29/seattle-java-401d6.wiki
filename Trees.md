#Trees (Binary and Binary Search)

## Common Terminology for Trees:
*Node - Individual item/data that makes up the data structure
*Root - First/top Node in a tree
*Left Child - The node positioned to the left of the root
*Right Child - The node positioned to the right of the root
*Edge - The link between two nodes
*Leaf - The node that does not contain either a left child or a right child node
*Height - Determined by the number of edges from the root to the bottom-most node

## Visual Example
![Example of Tree Structure](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-15/resources/images/BinaryTree1.PNG)

## Traversals
1) Depth First
2) Breadth First

### Depth First
* Traverses the depth(height) of the tree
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
** When the first root is encountered the value of the root will be output to the console, the program will look for root.LeftChild and root.RightChild (these will be false and will end the execution of the method call), the root Node will 'pop' off the call stack, and the root will be assigned to the Node 'above' it. Subsequent roots will check for children depending on what has been run on it so far.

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
*