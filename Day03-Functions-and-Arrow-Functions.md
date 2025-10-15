# Day 3 — Functions & Arrow Functions

## 🎯 What You'll Learn Today

- What functions are and why they're useful
- How to create and use functions
- Different ways to write functions in JavaScript
- How to pass information into functions
- How to get information back from functions

## 📚 The Big Picture

Functions are like recipes or instructions. Just like a recipe tells you how to make a cake, a function tells JavaScript how to do a specific task. You can use the same recipe (function) over and over again to make different cakes (get different results).

## 🔍 Step-by-Step Learning

### What Are Functions?

Functions are reusable blocks of code that:

1. Take some input (like ingredients for a recipe)
2. Do something with that input (like mixing and baking)
3. Give you back a result (like a finished cake)

### Why Use Functions?

- **Reusability**: Write once, use many times
- **Organization**: Break big problems into smaller pieces
- **Debugging**: Easier to find and fix problems
- **Testing**: Test each piece separately

## 🔧 Different Ways to Create Functions

### Method 1: Function Declaration (The Classic Way)

```javascript
function sayHello() {
  console.log("Hello, World!");
}

// How to use it:
sayHello(); // Prints: Hello, World!
```

**What this means:**

- `function` tells JavaScript "I'm creating a function"
- `sayHello` is the name of the function (you choose this)
- `()` means this function doesn't need any input
- `{}` contains the instructions for what the function does

### Method 2: Function Expression (Storing in a Variable)

```javascript
let sayHello = function () {
  console.log("Hello, World!");
};

// How to use it:
sayHello(); // Prints: Hello, World!
```

**What this means:**

- `let sayHello` creates a variable
- `function()` creates a function and stores it in the variable
- Everything else works the same

### Method 3: Arrow Function (The Modern Way)

```javascript
let sayHello = () => {
  console.log("Hello, World!");
};

// How to use it:
sayHello(); // Prints: Hello, World!
```

**What this means:**

- `let sayHello` creates a variable
- `() =>` is the arrow function syntax
- `{}` contains the instructions

## 📥 Functions with Input (Parameters)

### Function Declaration with Parameters

```javascript
function greet(name) {
  console.log("Hello, " + name + "!");
}

// How to use it:
greet("Sarah"); // Prints: Hello, Sarah!
greet("John"); // Prints: Hello, John!
greet("World"); // Prints: Hello, World!
```

### Arrow Function with Parameters

```javascript
let greet = (name) => {
  console.log("Hello, " + name + "!");
};

// How to use it:
greet("Sarah"); // Prints: Hello, Sarah!
```

### Multiple Parameters

```javascript
function addNumbers(a, b) {
  let result = a + b;
  console.log(a + " + " + b + " = " + result);
}

// How to use it:
addNumbers(5, 3); // Prints: 5 + 3 = 8
addNumbers(10, 20); // Prints: 10 + 20 = 30
```

## 📤 Functions that Return Values

### Function Declaration with Return

```javascript
function add(a, b) {
  let result = a + b;
  return result; // This sends the result back
}

// How to use it:
let sum = add(5, 3);
console.log(sum); // Prints: 8

// Or use it directly:
console.log(add(10, 20)); // Prints: 30
```

### Arrow Function with Return

```javascript
let add = (a, b) => {
  return a + b;
};

// How to use it:
let sum = add(5, 3);
console.log(sum); // Prints: 8
```

### Arrow Function with Implicit Return

```javascript
// When you have just one line, you can skip the {} and return
let add = (a, b) => a + b;

// How to use it:
let sum = add(5, 3);
console.log(sum); // Prints: 8
```

## 🔄 Function Hoisting (The Weird Part)

### Function Declarations are Hoisted

```javascript
// This works! Function declarations are moved to the top
sayHello(); // Prints: Hello, World!

function sayHello() {
  console.log("Hello, World!");
}
```

### Function Expressions are NOT Hoisted

```javascript
// This doesn't work! Function expressions are not hoisted
sayHello(); // ❌ Error!

let sayHello = function () {
  console.log("Hello, World!");
};
```

## 🎯 Real-World Examples

### Example 1: Temperature Converter

```javascript
function celsiusToFahrenheit(celsius) {
  let fahrenheit = (celsius * 9) / 5 + 32;
  return fahrenheit;
}

// How to use it:
let temp = celsiusToFahrenheit(25);
console.log("25°C is " + temp + "°F"); // Prints: 25°C is 77°F
```

### Example 2: Check if a Number is Even

```javascript
function isEven(number) {
  if (number % 2 === 0) {
    return true;
  } else {
    return false;
  }
}

// How to use it:
console.log(isEven(4)); // true
console.log(isEven(7)); // false
```

### Example 3: Create a Greeting Message

```javascript
function createGreeting(name, age) {
  let message = "Hello, " + name + "! You are " + age + " years old.";
  return message;
}

// How to use it:
let greeting = createGreeting("Sarah", 25);
console.log(greeting); // Prints: Hello, Sarah! You are 25 years old.
```

## 💻 Task: Calculator Functions

Create a calculator with four basic operations.

### Step 1: Understanding the Task

We want to create four functions:

- `add` - adds two numbers
- `subtract` - subtracts two numbers
- `multiply` - multiplies two numbers
- `divide` - divides two numbers

### Step 2: Planning Your Approach

1. Create each function with two parameters
2. Each function should return the result
3. Test each function with different numbers

### Step 3: Starter Code

```javascript
// Add function
function add(a, b) {
  // Your code here
}

// Subtract function
function subtract(a, b) {
  // Your code here
}

// Multiply function
function multiply(a, b) {
  // Your code here
}

// Divide function
function divide(a, b) {
  // Your code here
}

// Test your functions
console.log(add(5, 3)); // Should print: 8
console.log(subtract(10, 4)); // Should print: 6
console.log(multiply(3, 7)); // Should print: 21
console.log(divide(15, 3)); // Should print: 5
```

### Step 4: Test Cases

```javascript
// Test with different numbers
console.log(add(100, 200)); // 300
console.log(subtract(50, 25)); // 25
console.log(multiply(4, 5)); // 20
console.log(divide(20, 4)); // 5

// Test with decimals
console.log(add(1.5, 2.5)); // 4
console.log(divide(7, 2)); // 3.5
```

### Step 5: Bonus Challenges

1. Create an arrow function version of each operation
2. Add error handling for division by zero
3. Create a function that can do any operation based on a parameter
4. Add a function that calculates the area of a rectangle

## 🧠 Reflection

What's the difference between function declarations and expressions?

**Think about:**

- When would you use a function declaration vs. a function expression?
- What are the benefits of arrow functions?
- How do parameters make functions more useful?
- Why is the `return` statement important?

**Write your answer here:**

```
[Your reflection goes here - just a few sentences about what you learned]
```

## 📖 Additional Reading

- [MDN: Functions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Functions)
- [MDN: Arrow Functions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Arrow_functions)

## ✅ Success Criteria

- [ ] I understand what functions are and why they're useful
- [ ] I can create functions using function declarations
- [ ] I can create functions using function expressions
- [ ] I can create arrow functions
- [ ] I understand how to use parameters
- [ ] I understand how to use the `return` statement
- [ ] I successfully created a calculator with four operations
- [ ] I can debug function-related issues

## 🎉 Congratulations!

You've learned one of the most important concepts in programming! Functions are the building blocks that let you create complex programs by combining simple pieces. Tomorrow we'll learn about objects and arrays - ways to store and organize multiple pieces of data together!
