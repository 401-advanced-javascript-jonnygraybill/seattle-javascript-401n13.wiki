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