## `What is adjacency matrix`
* It is one of the ways of implementing the graph.
* It's also called 2D-array.

## `How the connections are represented`
<img width="442" alt="Screenshot 2024-03-10 at 7 24 08 PM" src="https://github.com/devrath/studious-ds-adventure/assets/1456191/9581369e-6cd7-4b8a-aeb1-c37dc262070b">

* Here `John` is connected to `Mary`,`Bob`, and `Alice`.
* Adjacency matric is easy to implement. All we need is a 2-dimensional array.

## `Operations of adjacency matrix`
### `Operation`->`Adding a Vertex`
<img width="532" alt="Screenshot 2024-03-10 at 8 09 24 PM" src="https://github.com/devrath/studious-ds-adventure/assets/1456191/405c21df-8f6e-49dd-a89a-d13f66da1275">

* Here we create a new matrix with one extra row and one extra column.
* Then copy all the elements from the old matrix to a new matrix.
* There are `n-items` and add operation is `n2`.
* `ADD-OPERATION` is `V2`

### `Operation`->`Removing a Vertex`

<img width="449" alt="Screenshot 2024-03-10 at 8 24 04 PM" src="https://github.com/devrath/studious-ds-adventure/assets/1456191/e980352d-cecf-40ee-b546-665f6ac45f16">

* Here also, We need to create a new smaller matrix and copy the elements
* This is also `O(V2)`

### `Operation`->`Adding an Edge`

<img width="620" alt="Screenshot 2024-03-10 at 8 25 52 PM" src="https://github.com/devrath/studious-ds-adventure/assets/1456191/9cab83dc-1bc0-43b8-9226-4f52b98e0a97">

* Here we store the item and their index in the `HashMap`.
* So we will get the position of the index of them and map the position of the edge.
* Adding the edge is also O(1).

### `Operation`->`Removing an Edge`
* Removing the edge is also O(1).

### `Operation`->`Finding all the nodes adjacent to a node or the nodes that are directly connected to that node`
<img width="463" alt="Screenshot 2024-03-10 at 8 36 59 PM" src="https://github.com/devrath/studious-ds-adventure/assets/1456191/e0333781-cba5-44a4-9b6e-5f9eb240e211">

* First we will use the `HashTable` to find the index of the `Alice` which is 3.
* Then we check every item in this row to find the connected nodes.
* So finding the neighbors runs in O(V).

## `Complexities reference`
<img width="289" alt="Screenshot 2024-03-10 at 8 56 44 PM" src="https://github.com/devrath/studious-ds-adventure/assets/1456191/c34c7975-baad-4418-b756-769bb490a083">

## `Problems with Adjacency Matrix`
* The problem with adjacent matric is the size needed to allocate the nodes.
* Say there are `n-items` in the matrix ---> The `space-complexity` is `O(n2)`.
* If the matrix has `1000` nodes the entries would be `1000000` entries.