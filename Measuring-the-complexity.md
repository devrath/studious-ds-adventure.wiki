<p align="center">
  <img src="https://github.com/devrath/studious-ds-adventure/blob/main/assets/complexitydiagram.png">
</p>


## Measuring the complexity
* Time and space complexity is measured using the `Big-O` notation.
* Sometimes we can improve time `complexity` by the `trading off` with `space complexity` and vice-versa.

### `Big-O` 
* This is used to measure the `time complexity`, meaning the performance of an algorithm.
* Using this analysis, we can determine if the program is scalable or not.
* Say, you write a program and it runs quickly on your computer does not mean it will run quickly when the size of the input grows.
* Certain operations are more or less costly depending on what data structures we use.
  * `Accessing an element` in an `array` is fast but if you want to constantly `remove` an element from an `array` or add an element to an array, it can be `expensive` since constantly we have to `resize the array`.
  * So if our task involves constantly removing and adding an element, we need to use a `linkedlist` But the catch here is accessing the element from a `linked list` is slow


