# Functional Programming
Functional programming is a philosophy. It is the opinion of the writer that 'functional' is not meant in the sense that a skateboard is 'functional' if it has four wheels and rolls. Instead 'functional' is meant to literally refer to _functions_. This is evidenced by the central practice employed by people of the functional programming faith, reducing code into functions as much as possible and making those functions only depend on their inputs to give outputs. 
### reusability
While it is a hip and groovy buzz word, the term 'reusability' also means something. When a function is 'pure' (only relies on it's inputs and produces no side-effects), **it can be used anywhere in the code base with the same behavior**. This is a big deal because it will lighten your load and clean up your code. That rhymes. As best you can, it is a good idea to practice functional programming.

# Classes
Classes are syntactically convenient but are actually not different from function-based prototypal inheritance. We will use a classic example. 

```javascript
function Vehicle(color, year) {
   this.color = color;
   this.year = year;
}
Vehicle.prototype.crash = () => console.log('the dog gam plane has crashed into the mountain!')

function Bike() {
   Vehicle.call(this, color, year) 
}

Bike.prototype.ride = () => console.log('riding');
```

We can see that the Bike is also a Vehicle, and can inherit things from the prototype, such as crash()!.
The same thing is said for ES6 Classes.. They are just easier to read. So we use them.

```javascript
class Vehicle{
   constructor(color, year) {
      this.color = color;
      this.year = year;
   }
   crash() {
      console.log('we crashed..');
   }
}

class Bike extends Vehicle{  //extends is how we define who the parent is.
  //no constructor needed! But...
  super(color, year); //we can choose to stick this in here, which allows us to inherit things from the constructor in the parent, if we so choose
  ride() {
  }
```

As we can see **extends** is how we choose our parent for inheritance. In this case, any instance of a Bike will be able to crash(), just as a Vehicle can. 
### Prototypes
The instance of the Class is not where the definitions of the functions live. As with all prototype functions, they live in memory in one place, at the definition of the class, and are passed by reference onto the instances of the classes. Have we ever seen the weird \_proto\_ thingy on arrays and objects when we view them in the chrome debugger? You bet we have! Those are references to the functions we know and love, such as map(), filter() Object.keys() etc...





