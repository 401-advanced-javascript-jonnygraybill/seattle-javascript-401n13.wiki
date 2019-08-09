# Trees

### Binary Trees

* Binary Trees are trees that only contain no more than 2 children. There is not a specific sorting order for a binary tree. Nodes can be added into a binary tree wherever space allows.

* Because there is no structure to where nodes are “supposed to go” in a binary tree, it really doesn’t matter where a new node gets placed.

* One strategy for adding a new node to a binary tree is to fill all “child” spots from the top down. To do so, we would leverage the use of breadth first traversal.

* During the traversal, we will find the first node that does not have 2 child nodes, and insert the new node as a child. Prefer filling from left to right.

* In the event you would like to have a node placed in a specific location, you need to reference not only the new node that is created, but also the parent node, to which the new node is attached.


### Binary Search Trees

* A binary search tree is a type of tree that does have structure attached to it. In a binary search tree, the tree is organized in a manner where all values that are smaller than the root are placed to the left, and all values that are larger than the root are placed to the right.

* Searching a BST can be done quickly, because all you do is compare the node you are searching for against each root of the tree. Dependent on the value being larger or smaller, will determine the direction on which you will traverse.

* Here is an example:

  * Let’s say we are searching for the node that contains 60. First thing we do is compare 60 against the root. We can see that 60 is less than 100, so we will go left.
  * We then compare 60 against the next root, 50.
  * We know that 60 is greater than 50, so we will go right.
  * Next, we compare 60 against 75. We know that 75 is greater than 60, so we go left.
  * Finally, we compare 60 against 60. These numbers are exactly the same which tells us we found our node. We then return our node back to the user.

* The best way to approach a BST search is with a while loop. The condition within this while loop would be to keep running until it hits a leaf.

The reason for this condition is because, again, the structure of the tree. We should always be able to pin point the exact location of the node we are searching for, we will only ever have to go, at most, the height of the tree (from root -> leaf).