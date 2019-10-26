# [Stacks and Queues](https://codefellows.github.io/seattle-javascript-401n14/curriculum/data-structures-and-algorithms/cc-10/resources/stacks_and_queues.html)

### What is a Stack
- A stack is a data structure that consists of Nodes
   - Each Node references the next node in the stack, but does not reference it’s previous
- Common terminology for a stack is
   - Push - Nodes or items that are put into the stack are pushed
   - Pop - Nodes or items that are removed from the stack are popped
   - Top - This is the top of the stack.
   - Peek - When you
- Peek you will view the Top node in the stack
      - If the stack is empty, and you don’t Peek, you will receive a NullReferenceException if you attempt to Pop
- When adding a node, you essentially want to Push it into the stack and then re-assign the Top to newly added node
- Popping a node off a stack the action of removing a node from the top
- FILO concept: First In Last Out
- LIFO concept: Last In First Out

### What is a Queue
- Common terminology for a queue is
   - Enqueue - Nodes or items that are added to the queue.
   - Dequeue - Nodes or items that are removed from the queue.
   - Front - This is the front/first node of the queue.
   - Rear - This is the rear/last node of the queue.
   - Peek - When you Peek you will view the Top node in the stack
      - If the stack is empty, and you don’t Peek, you will receive a NullReferenceException
- When you add an item to a queue, you use the Enqueue action
- When you remove an item from a queue, you use the Dequeue action
- FIFO: First In First Out
- LILO: Last In Last Out