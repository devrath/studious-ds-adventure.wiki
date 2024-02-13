<div align="center">
  <img src="https://github.com/devrath/studious-ds-adventure/assets/1456191/dd5aba98-2801-4324-9710-383a38cb834e" 
       alt="Hash Table" 
       width="400" 
       height="300">
</div>

* Hashing is a way to map the 🔑 of any type whether it's a `string` or any other object to a random position in the memory.
* If we can do that we will be able to map that key to the corresponding array index.
* A `Hash function` is responsible for mapping a key to an address.
* The hash function maps to a slot of the array.

## `Mapping hash in HashTable`
<div align="left">
  <img src="https://github.com/devrath/studious-ds-adventure/assets/1456191/8aa8e4ca-4c28-4331-a341-053636e9081a" 
       alt="Hash Table" 
       width="574">
</div>

* Observe that there are `<Key,Value>` pairs. 
* Now in the hash function we pass a `key` to it and the function returns the address at which the value is located.
* There can be a simple formula to calculate the address.
  * The size of the array that holds the values is 10(Just for assumption).
  * Now make the operation (`key` **%** `Size-of-array`) = `Remainder`
  * `Remainder` will be the address at which the value will be taken.
* If the remainder will be the same for multiple keys, It leads to collision which needs to be handled.



## `Collision`
When we pass the key to a `hash generating function` and it gives back a key that is already mapped to another object, We say `collision` has occurred.

### `Ways to resolve collision`
#### [`(a)`-`Chaining`]()
#### `(b)`-`Open Addressing`


### `Preventing the collision using chaining`
