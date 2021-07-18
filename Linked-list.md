## About Linked List
* Linked lists are one of the most commonly used data structures after arrays.
* They solve many problems faced by arrays.
* They are used to build more complex data structures.

## What is a Linked list 
* Linked list is a `data structure` that is used to store `data` in sequence.
* Unlike the arrays where the size is fixed and with a fixed number of elements, the Linked list can grow and shrink as needed.
* So they are like a sequence of nodes. The `Node` has `2 parts` one is the `info field` and the other is called the `address field`. A node has address field using which we point to the next node.
* So in the list, we say each node point to or references the next node in the list, thus this structure is called `linked list`.
* Now here in the list, we call first node the **`head`** and the last node as the **`tail`**.

## Time Complexity of operations
* **Lookup by value** --> Run time complexity is be **`O(n)`** - This is because in order to find an element, we need to traverse a list and find the element we are looking for. In the worst case scenario its at the end of thte list
* **Lookup by index** --> Run time complexity is be **`O(n)`** - This is because unlike the arrays where the elements are next to each other, the nodes of a list might be all over the momory distributed and connected to each other by the address vields in the chain. Thus in worst case scenario its O(n).
