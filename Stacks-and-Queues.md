# Stacks and Queues

* Pushing a node onto a stack will be an O(1) operation. This is because it takes the same amount of time, no matter how many nodes you have in the stack.

* When adding a node, you essentially want to Push it into the stack and then re-assign the Top to newly added node.

* Popping a node off a stack the action of removing a node from the top. When conducting a Pop, the Top node will be re-assigned to the node that lives below and the Top node is returned to the user.

* When conducting a Peek, you will only be viewing the Top node of the stack. Traditionally, you always want to Peek before conducting a Pop. This will ensure that you do not receive a NullExceptionError on your Pop action.

* When you add an item to a queue, you use the Enqueue action. This is done with an O(1) operation in time because it does not matter how many other items live in the queue, it takes the same amount of time to perform the operation.

* When you remove an item from a queue, you use the Dequeue action. This is done with an O(1) operation in time because it doesn’t matter how many other items are in the queue, you are still always removing the Front node of the queue.

* When conducting a Peek, you will only be viewing the Front node of the stack. Traditionally, you always want to Peek before conducting a Dequeue. This will ensure that you do not receive a NullExceptionError on your Dequeue action.