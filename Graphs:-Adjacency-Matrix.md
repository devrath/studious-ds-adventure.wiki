## `What is adjacency matrix`
* It is one of the ways of implementing the graph.
* It's also called 2D-array.

## `How the connections are represented`
<img width="442" alt="Screenshot 2024-03-10 at 7 24 08 PM" src="https://github.com/devrath/studious-ds-adventure/assets/1456191/9581369e-6cd7-4b8a-aeb1-c37dc262070b">

* Here `John` is connected to `Mary`,`Bob`, and `Alice`.
* Adjacency matric is easy to implement. All we need is a 2-dimensional array.

## `Operations of adjacency matrix`
### `Operation`->`Adding a Node`
<img width="532" alt="Screenshot 2024-03-10 at 8 09 24 PM" src="https://github.com/devrath/studious-ds-adventure/assets/1456191/405c21df-8f6e-49dd-a89a-d13f66da1275">

* Here we create a new matrix with one extra row and one extra column.
* Then copy all the elements from the old matrix to a new matrix.
* There are `n-items` and add operation is `n2`.
* `ADD-OPERATION` is `N2`



## `Problems with Adjacency Matrix`
* The problem with adjacent matric is the size needed to allocate the nodes.
* Say there are `n-items` in the matrix ---> The `space-complexity` is `O(n2)`.
* If the matrix has `1000` nodes the entries would be `1000000` entries.