## `Defining HashTable`
* Hash Tables are used for **very fast** `insertion` and `retrieval` of data. 
* The adding and retrieval of data happens in constant time.
* It is the collection of `key and value` pairs.
  * `Key` can be any type of object and necessarily need not have to be a `number`.
  * `Value` can also be any type of object.

## `Sample use-case`
* Consider a collection of records, where the `user` object consists of properties like `name`,`age`,`email`
* Here we can use the `email` field as the `key` for each object.
* You pass a `key` as an `email` to the  HashTable collection, It will return the corresponding employee.

#### `What other collection returns data in constant time` ----> `Arrays`
* We know that in `arrays`, when we pass the index we can get the value in constant time.
* But here we can pass only the `integer` as a key and we can't pass any other type here.

## `Hashing`
<div align="left">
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






