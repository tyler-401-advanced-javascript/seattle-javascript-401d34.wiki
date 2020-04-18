## What is? 
A hash table is a data structure for storing key/value pairs. Plain objects in JS function similarly. There is not a clear use-this-over-that rule in JS, as the benefits of a hash table are apparent in some situations and not others.

## Implementation

Hash tables can be thought of as an array of linked lists. Here is a visualization.

```
  [
    [thing] -->  [thing] --> [thing],
    [thing],
    [thing] --> [thing]
  ]
```
The way that we store items in a hash table is the key to its performance. 

### performance for lookups:  Best: O(1)   Worst: O(n)   Most common: O(1)

If we'd like to store a key/value, we pass the key to a 'hashing function'. This is a separate function that converts the key into a 'hash' ( index value for where to store it on the array). This function is mathematically guaranteed, so the same input will always give the same output 'hash' number. 

example. store 'tyler': 'person'  
1. pass the key to the hash function
```
hash('tyler') -->> 8
```

Great, now we stick that key/value pair at index 8. 

### Lookup

To do a lookup, again we pass the key to the same hashing function, and it spits out the index (8) where we can find the value. We then access the array at that value to complete the lookup. 

### Hashing

Hashing is a term that means converting something into a number. In our case, this number must be an index on our hash table. So the function should should take the modulus of the length of the hash table to return a valid index.

Example hash() function for strings with hash table array of length 10:
 ```javascript
  hash(input: string): number {
    let result = 0
    while (i < input.length) {
      result *= input.charCodeAt(i)
    }
    return result % input.length
  }
```

### collisions

There is a chance that two keys will hash to the same value. That is called a collision. If this happens, we chain the collided element onto the existing element, as seen in the hash table visualization above. 

In a well scaled and designed hash table, there should be few collisions. Some nomenclature: 

If there are many empty spaces and many collisions, examine the hash function and redesign it. 
If there are few empty spaces and few collisions, the table is operating at peak! 
If there are few empty spaces and many collisions, perhaps resize the table. 

## other.

There is a lot more to hash tables. A quick look at [wikipedia](https://en.wikipedia.org/wiki/Hash_table) will enlighten you to some concepts such as two-choice hashes and dynamic resizing, both advanced concepts of hash tables.


