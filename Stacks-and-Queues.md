![CF](http://i.imgur.com/7v5ASc8.png) 401 Advanced Javascript
=============================================================
Written 3/29/2019

### STACKS

Stacks are literally like stacked items: you deal with the on on the top first in order to get to the bottom.

#### Useful terms:
* FILO: First in Last out
* LIFO: Last in First out
* Top: The last item in the stack, the current item being addressed
* Push: putting an item at the the top of the stack
 
#### To push a node: 
* set the next of where you want it to go first
* then set the next of the node leading up to it
* in terms of pushing: Current top is the top of the stack. newNode's = thing to add. new node's next = current's next. current node's next = new node. current node = new node.

#### To Pop a node.:
*  create a reference named Temp that points to the same node that Top points to.
*  re-assign Top to the value that the Next property . 
* reassign top to the node before
* remove Node5 
* clear next property in current temp.
*  return the Temp node.
### Queues

Queues are like a flow or a line. You get in line, you wait your turn in line, and when you get to the front you get taken care of.

#### Queue Terminology
 
Queues are like a flow: you ce

* Enqueue - Nodes or items that are added to the queue.
* Dequeue - Nodes or items that are removed from the queue.
* Front - This is the front/first node of the queue.
* Rear - This is the rear/last node of the queue.
* Peek - When you Peek you will view the Top node in the stack. If the stack is empty, and you don’t Peek, you will receive a NullReferenceException.
* FIFO -first in first out
* LILO - Last in last out.

#### Enqueue
* ensure new enqueued item's next = null
* next of the current last item = enqueued item
* enqueued item is rear

#### 
* Dequeue
* Temp = front
* Front = front's next
*temp's next - null