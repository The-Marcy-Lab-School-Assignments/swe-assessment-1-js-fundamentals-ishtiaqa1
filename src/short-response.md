# Mod 1 Assessment - Short Response Section

Write your responses directly in this file. Follow markdown formatting guidelines.

---

## Section 1: Short Response

### Question 1
For this question the `currentStatus` variable is created inside the if statement which makes a **reference error** when we try to access it outside of the if statement. To avoid this error we can just create the variable before the if statement, set a value inside the if statement and print it after the if statement.

#### Corrected
The issue is that `currentStatus` is declared inside the `if` **block** using `let`, so it is **block-scoped** and cannot be accessed outside the **block**. `JavaScript` throws a `ReferenceError` because the **variable** does not exist in the **outer scope**. To fix this, `currentStatus` must be declared before the `if` statement so the **outer scope** can access it, and then have its value updated inside the **block**.


### Question 2
For this question we first set the `bestPlayer` to an object with the `name` property to Lebron James. Then we copy the memory address to the variable `theGOAT`, but we then change the `name` property to Michael Jordan in the bestPlayer variable. However, since theGOAT variable is just a copy of the memory address of bestPlayer they share the same object, so both of them would have "Michael Jordan" as their objects name properties value.

#### Corrected
`bestPlayer` is an **object** with a `name` **property** set to `Lebron James`. When `theGOAT` is **assigned** to `bestPlayer`, it does not copy the `object`, it copies the **reference** to the same **object** in **memory**. Changing `bestPlayer.name` to `Michael Jordan` updates the single shared **object**, so both `bestPlayer.name` and `theGOAT.name` become **Michael Jordan**. This happens because **objects** in `JavaScript` are stored by **reference**, not by **value**.

### Question 3
This would cause and print an error because although theHustler in the shoutout function is in another scope, theHustler before it is a global const variable which cannot be changed. So, `const theHustler = 'Paul';` is not a valid assignement. It would be better to rename the variable.

#### Corrected
This code throws an error because `theHustler` is already **declared** as a **global** `const` **variable**, and **constants** cannot be **redeclared** or **reassigned** in the same **scope** chain. Inside the `function`, the line `const theHustler = 'Paul'` attempts to declare another **constant** with the same name, which is not allowed. Even though the `function` has its own **scope**, `JavaScript` still detects the conflicting **constant** name. The fix is simply to use a different **variable** `name` inside the `function`.


### Question 4
According to [MDN Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/rest_parameters) **rest parameters** are a way for us to allow a function to take an indefinite number of arguements as an array. They also go ahead and say that functions can only have one **rest parameter**, and must be the last parameter in a function.

To signify a rest parameter you have to use the ... notation as a prefix. This is a very helpful tool, as it allows users and developers the ability to have varying numbers of inputs, and allow our functions the capability to do so. 

Here is an example of rest parameters helping us to find sums of more than one parameter:

```javascript
const sum = (...nums) => {
    let total = 0;
    for (const num of nums) {
        total += num;
    }
    return total;
}

console.log(sum(1, 2, 10)); // 13
console.log(sum(5)); // 5
console.log(sum(100, 200, 800, 1, 1, 1)); // 1103;
```


### Question 5
A scope is a way for us to have context in our code from what is being executed. This would allow some code or expressions to be refrenced and some unable to be refrenced. Scopes can also have a heriarchy according to MDN Docs, so there can be a child scope and a parent scope, the child can access the parents scope but the parent cannot access the childs scope. 

Think of it as your home and the neighbourhood your in, you and only you in your neighbourhood has acces to your home, but you all share the neighbourhood, the parks etc. Its kind of like that, where you may have something others cannot access but you have things you can access from the community. You can even affect those things in your community or change them, but others cannot access or change your home.

```javascript
let park = 'park'

const myHome = () => {
    let myBackYard = 'myBackYard';
    console.log(myBackYard); // 'myBackYard'
    console.log(park); // 'park'
    park = 'community park';
}

myBackYard = 'everyones backyard'; // error
console.log(park); // 'community park'
console.log(myBackYard); // error
```

#### Corrected
A **scope** determines where **variables** and `functions` can be accessed in a program. `JavaScript` uses a **nested scope** system where inner **scopes** can access **variables** from outer **scopes**, but outer **scopes** cannot access **variables** declared inside inner **scopes**. This creates a one-way accessibility chain. For example, a **variable** declared inside a `function` is private to that `function`, but a `function` can still read global **variables** declared outside of it. This hierarchy ensures that **variables** stay organized and prevents accidental access to values that are meant to remain local.


### Question 6
Modules are basically like javascript code that we can borrow from other developers. These are like open source libraries that make coding a bit easier, simplifying our code and reducing the amount of code we have to write. These modules are time solving solutions to code that "repeats", so we import it so it doesnt have to.

```javascript
const prompt = require('prompt-sync'); // import prompt-sync

const name = prompt('Choose a name'); // using import
```
This is an import and a use of the module prompt sync.

```javascript 
const madlib = (name, verb, quantity, item, newItem, isHappy) => {
  console.log(`There once was a man named ${name}.`);
  console.log(`Every day he would ${verb} with his ${quantity} ${item}s`);

  if (isHappy) {
    console.log(`But then, he found a ${newItem} and everything changed!`);
  } else {
    console.log(`But then, a ${newItem} took over his life and he couldn't ${verb} again!`);
  }

  console.log("The end.")
}

module.exports = madlibs; //default export
```

This is the exporting of a function called madlibs, and it is only one export so it is a default export.

#### Corrected
**Modules** allow us to split `JavaScript` code into separate files and reuse functionality without rewriting it. Using `require` lets us **import** another file or library, and using `module.exports` lets us **export** `functions` or values from a file. This is useful for organizing code and keeping related logic grouped together. For example, **importing** `prompt-sync` brings in external functionality, and exporting a function like `madlib` allows other files to use it by `requiring` the **module**.


### Question 7
This function will return `['apple', 'banana', 'cherry']` to the variable fruitsMinusOne and fruits will remain `['apple', 'banana', 'cherry', 'date']`. 

The function used the ... spread operator which allows us to create a copy of the array. This function is pure entirely because it copies the elements from the original array and recreates the given array with a change but leaves the original unmutated or unchanged. 

This is important because we will still have the original array in case we need to access the removed element for example. 

#### Corrected
The **spread operator** `...` is used to create a copy of the original `array` and remove the last **element** without **mutating** the original. This makes the `function` **pure**, meaning it returns a `new` `array` based on the **input** but does not change the **input** itself. After running the `function`, `fruitsMinusOne` becomes `['apple', 'banana', 'cherry']`, while the original `fruits` `array` stays `['apple', 'banana', 'cherry', 'date']`. This is important because **pure** `functions` avoid side effects and make code easier to reason about.

### Question 8

For a whole shopping cart or only one item I would use a object and maybe a combination of arrays. This is because it can hold multiple of the same item, multiple other items, the prices, the totals, etc.

Heres an example of what I mean:

```javascript
const shoppingCart = {
    items : [{
        item: 'apple',
        price: '0.69',
    }]
    subtotal: '0.69',
    tax: '0.21',
    total: '1.00'
}

console.log(shoppingCart.items) // {item:'apple,price'0.69'}
```

This object allows us to have more details in our data and allows us to use or access them as well using dot notation or bracket notation. It even allows us to easily add and delete from the object as well. 
