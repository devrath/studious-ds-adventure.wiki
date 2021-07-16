## `About Arrays`
* Arrays are built into most programming languages.
* We use arrays to store items `sequentially`.  

<p align="center">
  <img src="https://github.com/devrath/studious-ds-adventure/blob/main/assets/array_sample.png">
</p>

### `Advantages of arrays` 
* Arrays are the optimal data structures when we are trying to access the data via the index 
* because the retrieval of the element from the array via the index is O(1)

### `Dis-advantages of arrays` 
* Arrays are static meaning when creating the arrays we need to mention the size, As a result, we need to know ahead of time how many items we need to store in an array.
* Possibility may arise that we end up allocating more space than needed and end up losing the space.
* Another possibility is that we may also end up needing more space and as a result requiring to resize the array into a new array and copy all the elements from the old array to the new array.
* Run time complexity of this might be O(n) - This is because the cost of copying the items from the old array to the new array is O(n) since complexity increases with size of the input 

  