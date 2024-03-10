## `What is Adjacency List`
<img width="542" alt="Screenshot 2024-03-10 at 10 26 15 PM" src="https://github.com/devrath/studious-ds-adventure/assets/1456191/4ecb21f6-8292-4a3d-9871-bf3e58e0f382">

* Here we have an array of `linked lists`.
* In every element of the array, We have a linked list.
* The linked list contains the index of adjacent neighbors of a given node
* The `john` is present in the `0` index and the `linked-list` at zero position contains the edges `1`, `2`, and `3` meaning that the `john` is connected to `Mary`, `bob` and `Alice`.

## `Space efficiency`
We are storing only the edges that exist, so this is more space-efficient than the matrix.