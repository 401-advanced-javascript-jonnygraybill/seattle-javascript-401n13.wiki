## Inheritance

* Factory function using `Object.create()`. In JavaScript, any function can create new objects. When it’s not a constructor function, it’s called a factory function
```JavaScript
const proto = {
  hello () {
    return `Hello, my name is ${ this.name }`;
  }
};
const greeter = (name) => Object.assign(Object.create(proto), {
  name
});
const george = greeter('george');
```

* You can avoid property delegation by setting the prototype to `null` using `Object.create(null)` - but this isn't very good for storing state - everything gets mutated. You have to make a new copy first.

* Concatenative inheritance is the process of copying the properties from one object to another, without retaining a reference between the two objects. It relies on JavaScript’s dynamic object extension feature.

* Cloning is a great way to store default state for objects: This process is commonly achieved using `Object.assign()`. Prior to ES6, it was common to use similar `.extend()` methods from Lodash, Underscore, or jQuery.

```JavaScript
const proto = {
  hello: function hello() {
    return `Hello, my name is ${ this.name }`;
  }
};
const george = Object.assign({}, proto, {name: 'George'});
const msg = george.hello();
console.log(msg); // Hello, my name is George
```

## Functional Inheritance

* Functional inheritance makes use of a factory function, and then tacks on new properties using concatenative inheritance.

* Functions created for the purpose of extending existing objects are commonly referred to as functional mixins. The primary advantage of using functions for extension is that it allows you to use the function closure to encapsulate private data. In other words, you can enforce private state.

## Objects

* In Chapters 1 and 2, we explained how the this binding points to various objects depending on the call-site of the function invocation. But what exactly are objects, and why do we need to point to them? We will explore objects in detail in this chapter.

* Objects come in two forms: the declarative (literal) form, and the constructed form.

 * The literal syntax for an object looks like this:

```JavaScript
var myObj = {
	key: value
	// ...
};
```
   * The constructed form looks like this:

```JavaScript
var myObj = new Object();
myObj.key = value;
```
* The constructed form and the literal form result in exactly the same sort of object. The only difference really is that you can add one or more key/value pairs to the literal declaration, whereas with constructed-form objects, you must add the properties one-by-one.

** Note: It's extremely uncommon to use the "constructed form" for creating objects as just shown. You would pretty much always want to use the literal syntax form.