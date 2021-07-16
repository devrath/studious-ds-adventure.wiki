<p align="center">
  <img src="https://github.com/devrath/studious-ds-adventure/blob/main/assets/complexitydiagram.png">
</p>


| **`Contents`** | Notation |
| -------------- | -------- |
| [Measuring the complexity](https://github.com/devrath/studious-ds-adventure/wiki/Measuring-the-complexity#measuring-the-complexity) | |
| [Constant time](https://github.com/devrath/studious-ds-adventure/wiki/Measuring-the-complexity#measuring-o1---constant-time) | O(1) |
| [Linear time](https://github.com/devrath/studious-ds-adventure/wiki/Measuring-the-complexity#measuring-on---linear-time) | O(n) |
| [Quadratic time](https://github.com/devrath/studious-ds-adventure/wiki/Measuring-the-complexity#measuring-on2---quadratic-time) | O(n2) |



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


## `Measuring O(1)` - Constant time
* Consider the snipped below where we print a value to the screen. 
* Here the time complexity is `O(1)`
```kotlin
fun printData(inputData : IntArray){
        System.out.println("Data"+inputData[0])
}
```
* If there are two print statements, Still the time complexity is `O(1)`
* This is because since we use an array and we are accessing it by index, it uses a constant amount of time 
```kotlin
fun printData(inputData : IntArray){
        System.out.println("Data"+inputData[0])
        System.out.println("Data"+inputData[1])
}
```
* We are just trying to get the approximate amount of time and not the exact time since the execution time differs from system to system.
* _**`The time complexity increases constantly as the size of the input increases`**_


## `Measuring O(n)` - Linear time
* _**`The time complexity increases Linearly as the size of the input increases`**_
* Consider a for loop and in each iteration, we are printing a value. Now if the loop maximum size is `5` then there are `five` iterations and if the loop size is `n` thus there are `n` iterations.
* Consider there are `2 for loops` in a function from a single input then, its `n+n`, finally the result is `n`
* Consider there are `2 for loops` in a function and this time there are 2 inputs to functions then, its `m+n`, still finally the result is `n`

## `Measuring O(n2)` - Quadratic time
