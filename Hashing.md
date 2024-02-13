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

## `Collision`
When we pass the key to a `hash generating function` and it gives back a key that is already mapped to another object, We say `collision` has occurred.

### `Ways to resolve collision`
#### `(a)`-`Chaining`
#### `(b)`-`Open Addressing`