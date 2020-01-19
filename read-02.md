## Inheritance and the prototype chain

### Inheriting properties:

JavaScript objects are dynamic "bags" of properties (referred to as own properties). JavaScript objects have a link to a prototype object. When trying to access a property of an object, the property will not only be sought on the object but on the prototype of the object, the prototype of the prototype, and so on until either a property with a matching name is found or the end of the prototype chain is reached

### Inheriting "methods":


JavaScript does not have "methods" in the form that class-based languages define them. In JavaScript, any function can be added to an object in the form of a property. An inherited function acts just as any other property, including property shadowing as shown above (in this case, a form of method overriding).

## Global context

In the global execution context (outside of any function), this refers to the global object whether in strict mode or not.

## Function context
Inside a function, the value of this depends on how the function is called.



