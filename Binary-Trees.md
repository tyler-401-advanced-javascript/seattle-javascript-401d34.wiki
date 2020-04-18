Oh, glorious trees. 

# Binary Tree
A binary tree is a data structure of linked nodes, where each node has a left and a right property, which are pointers to another node on a tree. To be a binary tree, each node can only have two children, and no node can have a child which is at or above its level. Here is a visualization: 

Example node: 
```
{
value: <any>
left:  <node>
right: <node>
}
```

example structure: 

```
     ___4___
    /.      \
   3.        1
  / \.       / \ 
0.4 null.  -900  101

```

Binary trees are very useful because they can store a lot of data a close distance to the 'root'

### Root
The root of a binary tree is the top of the tree. It is usually the entry point. 
However, the 'root' is also dependent on your frame of reference. Since there is no reference from any node to a node at its level or above, there is no way to know if you are at the top of a tree or not. A node has no consciousness of its parent. 

For instance, the '3' has no idea that it is not the root. All it knows is that it has children.

This property is crucial for traversal! 

# Binary Search Tree
A variation on the regular binary tree, the BST is a tree that has rules about where values are stored. This makes searching for a value much faster.  Here is an example of a BST. 

```
    ___5___
   /.       \
  3.         9
 / \        / \ 
0   4      8.  12

```

# Traversal 
traversal can happen in one of two ways. These refer to the order in which we visit the nodes.

## Depth first
Depth first means that we will pick a direction and go into the tree as 'deep' as we can before backing up and going as deep as we can in the other direction. 

The above tree would be visited in this order: `[5,3,0,4,9,8,12]`

Depth first traversals are always implemented recursively (though they dont have to be) 
To accomplish this we call a function that takes a node and visits each of the node's children with a call to the function. 

```
function (root)
 if root is a node.  // base case
 function (left child)  //recursive cases
 //output some data
 function (right child)

```

You can see how the left child will become the new 'root', and the same question will be asked of it. Its children will then be visited, and so on. Each recursive call will add a new stackframe to the call stack, freezing the previous one. 

### Base case 
When we finally reach the bottom of the tree, and both left and right child function calls return, the parent function will return and the current stack frame will be popped off the stack. From this we can see that the maximum stack height is equal to the depth of the tree. 

### Ordering 
Where the output is written in relation to the two recursive cases determines the order in which the output will be displayed. 

  - Preorder.  -> the output is before the two recursive cases
  - In order.  -> shown above: the output is between the recursive cases
  - Post Order.-> the output is after the two recursive cases. 


## Breadth first

Breadth first traversals are usually implemented iteratively. A queue is created, representing a queue of nodes to visit. 

We start by adding the root to the queue (only guy in line). then we start our iterative loop.

1. Start by dequeuing the first node in line and 'visiting' it.
2. Add each of it's children to the queue, if they exist.
repeat! 

What ends up happening is:

```
    ___5___
   /.       \
  3.         9
 / \        / \ 
0   4      8.  12


            step                                   queue
1. dequeue the 5, queue the 3 and 9.   -->    5 . [3,9]
2. visit the 5. 
1. dequeue the 3, queue the 0 and 4.   -->    3 . [9,0,4]
2. visit the 3.  
1. dequeue the 9, queue the 8 and 12.   -->    9 . [0,4,8,12]
2. visit the 9.  
1. dequeue the 0, queue children (there are none).   -->    0 . [4,8,12]
2. visit the 0
1. dequeue the 4, queue children (none).   -->    4 . [8,12]
2. visit the 9. 
```

It's easy to see the base case now. The base case is when there is nobody left in the queue! 


