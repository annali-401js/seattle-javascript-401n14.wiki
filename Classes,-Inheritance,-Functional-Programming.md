# Classes, Inheritance, Functional Programming

## [Prototypal Inheritance](https://medium.com/javascript-scene/3-different-kinds-of-prototypal-inheritance-es6-edition-32d777fa16c9)
### Delegation / Differential Inheritance
- A delegate prototype is an object that serves as a base for another object
  - When you inherit from a delegate prototype, the new object gets a reference to the prototype
  - Method delegation can preserve memory resources because you only need one copy of each method to be shared by 
    all instances

### Concatenative Inheritance / Cloning / Mixins
- The process of copying the properties from one object to another, without retaining a reference between the two objects

### Functional Inheritance
- Functions created for the purpose of extending existing objects 

### Stamps
-  A composable factory function that returns object instances based on its descriptor
- Stamps have a method called `.compose()`
- When called the `.compose()` method creates new stamp using the current stamp as a base, composed with a list of composables passed as arguments
- A composable is a stamp or a POJO (Plain Old JavaScript Object) stamp descriptor

### Descriptor
- A meta data object which contains the information necessary to create an object instance
   - `methods` — A set of methods that will be added to the object’s delegate prototype.
   - `properties` — A set of properties that will be added to new object instances by assignment.
   - `initializers` — An array of functions that will run in sequence. Stamp details and arguments get passed to 
      initializers.
   - `staticProperties` — A set of static properties that will be copied by assignment to the stamp.

## [EJS Functional Programming](https://eloquentjavascript.net/1st_edition/chapter6.html)
- Using more abstract (or 'higher level') constructs results in more information and less noise
- Functions that operate on other functions are called higher-order functions
- Decompose algorithms into a combination of a few fundamental algorithms, which are invoked by name, and do not 
  have to be typed out again and again
- Shorter, clearer, and more pleasant code
- `Reduce` combines an array into a single value by repeatedly using a function that combines an element of the array with a base value
- `Map` goes over an array, applying a function to every element


## [Functional Programming In JavaScript](https://www.freecodecamp.org/news/functional-programming-in-js-with-practical-examples-part-1-87c2b0dbc276/)
- Write lots of small reusable functions and simply call them one after the other to get the result

### Currying
- Currying converts a function that takes multiple parameter into a function that takes a single parameter at a time

## [This & Object Prototypes](https://github.com/getify/You-Dont-Know-JS/blob/2nd-ed/this-object-prototypes/ch3.md)
- Objects come in two forms: the declarative (literal) form, and the constructed form
  - Literal syntax:
    `var myObj = {
	key: value
	// ...
      };`
   - Constructed form:
     `var myObj = new Object();
      myObj.key = value;`

- You can add one or more key/value pairs to the literal declaration
- Constructed-form objects, you must add the properties one-by-one
- Objects are collections of key/value pairs
   - Values can be accessed as properties, `.propName` or `["propName"]` syntax


## Video
- [Javascript Context Tutorial](https://www.youtube.com/watch?v=fjJoX9F_F5g)

## Bookmark
- [Node Errors Doc](https://nodejs.org/dist/latest-v6.x/docs/api/errors.html)

- [MDN Object Prototype](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/prototype)

- [MDN Classes](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes)