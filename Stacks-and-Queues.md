Both of these are data structures. They are fast! Both have O(1) time complexity for basic operations, making them good candidates for everyday use. 

# Stacks

 A stack can be analogized by visualizing a stack of cards. Only the top card is visible. When you `push` a card to the stack, that card is now visible and the card that was on top is now hidden. You can `peek` the stack by looking at the top card. You can `pop` the the stack by taking the top card off. Now you see the next card in the stack. 

### FILO
Stacks are first-in-last-out, meaning that when you add the first thing to the stack, it will be the last thing to get removed from the stack. 

### Stacks in code. 
The most commonly seen stack in code is the call stack. This represents the stack of function calls that your program has to make. When you make a call to a function, a 'stack frame' is added to the stack. This stack frame cant be removed from the stack unless it is at the top. This is useful for defining the order in which things will be resolved. 

```
function doMath(a, b) {
   a = hash(a)
   b = hash(b)
   return mult(a,b)
}
   
```

Here is an example of a function that calls other functions. Obviouslt `doMath` cannot resolve without hash() resolving and mult() resolving. 

- domath() gets pushed to the stack
- hash() gets pushed to the stack
- hash() gets popped from the stack
- hash() gets pushed to the stack
- hash() gets popped from the stack
- mult() gets pushed to the stack
- mult() gets popped from the stack
- finally, the doMath function returns and the stack is empty. Program execution complete. 

### Terms
  - push - put a card on top of the stack
  - pop - take the top card off the stack
  - peek - look at the top card.

  ( all are O(1). ) 

# Queues

queues are a data structure that is analogized by visualizing a waiting line. The first person into the line will be the first person admitted to the club. This is called: 

### FIFO
first-in-first-out is the principle by which queues work. This is useful for doing breadth first traversals of trees, and other things too! 

### Terms
 - enqueue - add a thing to the queue (at the back)
 - dequeue - take something from the front of the line
 - peek - same as a stack. Take a look at the first thing at the front of the queue. 

## implementations

This is typically implemented with an array. Arrays have a length property on them in JS, so we can enqueue an object in O(1) time by doing: `array[array.length] = the object`. We can dequeue in O(1) as well. somehow. Arrays cannot be shift()'ed in O(1) time. Perhaps a double linked list, where both ends are saved, is the answer. 