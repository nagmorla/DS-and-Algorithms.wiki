A doubly linked list (often abbreviated as DLL) is very much like a regular singly linked list (SLL).
Both DLL and SLL contain a pointer to the next node, as well as a data field to represent the actual value stored in the node.

### However, the difference between DLL and SLL is that the doubly linked list also contains a pointer to the previous node, not just the next node.

The previous pointer of the first node, and the next pointer of the last node is set to null. The previous pointer set to null indicates that this is the first node in the doubly linked list while the next pointer set to null indicates the node is the last node.

## Advantages
As each node has pointers pointing to the previous and next nodes, the doubly linked list can be traversed easily in forward as well as backward direction
You can quickly add the new node just by changing the pointers.
Similarly, for delete operation since we have previous as well as next pointers, the deletion is easier and we need not traverse the whole list to find the previous node as in case of the singly linked list.

## Disadvantages
Since there is an extra pointer in the doubly linked list i.e. the previous pointer, additional memory space is required to store this pointer along with the next pointer and data item.
All the operations like addition, deletion, etc. require that both previous and next pointers are manipulated thus imposing operational overhead.

 Access/Search : O(n)
 Insertion Header/Tail :  O(1) 
 Insertion at specific Position :  O(n) 

 remove Header/Tail :  O(1) 
 remove at specific Position :  O(n) 

