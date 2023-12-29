# Why recap of those javascript features
There exist a some features in javascript, which we will use a lot when writing & reading React code, and it is possible, that these features are fully known to you. So here is a quick recap so we're sure that everyone can understand the code discussed in this course.

## Object Destructuring
Destructure a javascript object into objects/primitives representing the fields of the object
```ts
const joe = { name: 'Joe', age: 20, home: 'Schlieren', size: 170 };
console.log(joe.name, joe.age);

const { name, age } = joe;
console.log(name, age); // "Joe", 20
```

## Array Destructuring
Similarly, arrays can be destructed:
```ts
const fruits = ["banana", "apple", "orange"];
  
const [firstFruit, secondFruit] = fruits;

console.log(firstFruit); // "banana"
console.log(secondFruit); // "apple"
```

## Using destructuring in function parameters
```js
function person({ name, age }) {
    …
}

person(joe);
```

using it with typescript
```ts
function person({ name, age }: Person) {
    …
}

person(joe);
```