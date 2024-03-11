## `What is Adjacency List`
<img width="542" alt="Screenshot 2024-03-10 at 10 26 15 PM" src="https://github.com/devrath/studious-ds-adventure/assets/1456191/4ecb21f6-8292-4a3d-9871-bf3e58e0f382">

* Here we have an array of `linked lists`.
* In every element of the array, We have a linked list.
* The linked list contains the index of adjacent neighbors of a given node
* The `john` is present in the `0` index and the `linked-list` at zero position contains the edges `1`, `2`, and `3` meaning that the `john` is connected to `Mary`, `bob` and `Alice`.

## `Space efficiency`
* We are storing only the edges that exist, so this is more space-efficient than the matrix.
* We have `V` vertices and if `E` represent the number of edges. The space complexity of the graph is `(V+E)`.

## `A Dense Graph`

<img width="411" alt="Screenshot 2024-03-11 at 10 27 36 AM" src="https://github.com/devrath/studious-ds-adventure/assets/1456191/38014360-16f1-47e2-8779-4a7fb1a82c3e">

* When every node is connected to every other node in the tree, It is called a dense graph.
* Here is the total number of edges (Because every node is connected to all other nodes apart from itself)
```kotlin
E = V * (V-1) = V2-V = V2
```
## `Time Complexities`
### `Adding a new node`
* This just involves adding a element to the list.
