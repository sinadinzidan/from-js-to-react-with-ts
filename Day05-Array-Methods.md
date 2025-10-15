# Day 5 — Array Methods

## 🎯 What You'll Learn Today

- Powerful methods for working with arrays
- How to transform arrays without changing the original
- How to filter arrays to find specific items
- How to combine array elements into a single value
- How to find specific items in arrays

## 📚 The Big Picture

Yesterday you learned the basics of arrays. Today you'll learn about array methods - special functions that make working with arrays much easier. Think of these methods as tools in a toolbox that help you manipulate lists of data efficiently.

## 🔍 Step-by-Step Learning

### What Are Array Methods?

Array methods are built-in functions that come with every array. They help you:

- Transform data (change each item)
- Filter data (find specific items)
- Search data (find one specific item)
- Combine data (reduce to a single value)

## 🔄 Transform Arrays: `map()`

The `map()` method creates a new array by transforming each element in the original array.

### Basic Example

```javascript
let numbers = [1, 2, 3, 4, 5];

// Double each number
let doubled = numbers.map(function (number) {
  return number * 2;
});

console.log(doubled); // [2, 4, 6, 8, 10]
console.log(numbers); // [1, 2, 3, 4, 5] (original unchanged)
```

### With Arrow Functions

```javascript
let numbers = [1, 2, 3, 4, 5];

// Double each number (arrow function version)
let doubled = numbers.map((number) => number * 2);

console.log(doubled); // [2, 4, 6, 8, 10]
```

### Real-World Example: Format Names

```javascript
let names = ["john", "sarah", "mike", "lisa"];

// Capitalize first letter of each name
let capitalizedNames = names.map((name) => {
  return name.charAt(0).toUpperCase() + name.slice(1);
});

console.log(capitalizedNames); // ["John", "Sarah", "Mike", "Lisa"]
```

## 🔍 Filter Arrays: `filter()`

The `filter()` method creates a new array with only the elements that pass a test.

### Basic Example

```javascript
let numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];

// Get only even numbers
let evenNumbers = numbers.filter(function (number) {
  return number % 2 === 0;
});

console.log(evenNumbers); // [2, 4, 6, 8, 10]
console.log(numbers); // [1, 2, 3, 4, 5, 6, 7, 8, 9, 10] (original unchanged)
```

### With Arrow Functions

```javascript
let numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];

// Get only even numbers (arrow function version)
let evenNumbers = numbers.filter((number) => number % 2 === 0);

console.log(evenNumbers); // [2, 4, 6, 8, 10]
```

### Real-World Example: Filter Students

```javascript
let students = [
  { name: "John", age: 20, grade: "A" },
  { name: "Sarah", age: 19, grade: "B" },
  { name: "Mike", age: 21, grade: "A" },
  { name: "Lisa", age: 18, grade: "C" },
];

// Get only students with grade A
let topStudents = students.filter((student) => student.grade === "A");

console.log(topStudents);
// [{ name: "John", age: 20, grade: "A" }, { name: "Mike", age: 21, grade: "A" }]
```

## 🔍 Find Specific Items: `find()`

The `find()` method returns the first element that passes a test.

### Basic Example

```javascript
let numbers = [1, 2, 3, 4, 5];

// Find the first number greater than 3
let found = numbers.find((number) => number > 3);

console.log(found); // 4
```

### Real-World Example: Find User

```javascript
let users = [
  { id: 1, name: "John", email: "john@example.com" },
  { id: 2, name: "Sarah", email: "sarah@example.com" },
  { id: 3, name: "Mike", email: "mike@example.com" },
];

// Find user by ID
let user = users.find((user) => user.id === 2);

console.log(user); // { id: 2, name: "Sarah", email: "sarah@example.com" }
```

## ✅ Check if Items Exist: `some()`

The `some()` method checks if at least one element passes a test.

### Basic Example

```javascript
let numbers = [1, 2, 3, 4, 5];

// Check if any number is greater than 3
let hasLargeNumber = numbers.some((number) => number > 3);

console.log(hasLargeNumber); // true
```

### Real-World Example: Check Permissions

```javascript
let userPermissions = ["read", "write", "delete"];

// Check if user can write
let canWrite = userPermissions.some((permission) => permission === "write");

console.log(canWrite); // true
```

## 🔄 Combine Elements: `reduce()`

The `reduce()` method combines all elements into a single value.

### Basic Example: Sum Numbers

```javascript
let numbers = [1, 2, 3, 4, 5];

// Sum all numbers
let sum = numbers.reduce(function (total, number) {
  return total + number;
}, 0);

console.log(sum); // 15
```

### With Arrow Functions

```javascript
let numbers = [1, 2, 3, 4, 5];

// Sum all numbers (arrow function version)
let sum = numbers.reduce((total, number) => total + number, 0);

console.log(sum); // 15
```

### Real-World Example: Count Items

```javascript
let items = ["apple", "banana", "apple", "orange", "banana", "apple"];

// Count how many apples
let appleCount = items.reduce((count, item) => {
  if (item === "apple") {
    return count + 1;
  }
  return count;
}, 0);

console.log(appleCount); // 3
```

## 🔗 Chaining Methods

You can combine multiple array methods together:

```javascript
let products = [
  { name: "Laptop", price: 1000, category: "Electronics" },
  { name: "Book", price: 20, category: "Education" },
  { name: "Phone", price: 800, category: "Electronics" },
  { name: "Pen", price: 2, category: "Office" },
  { name: "Tablet", price: 600, category: "Electronics" },
];

// Get electronics, double their prices, and sum them
let totalElectronicsValue = products
  .filter((product) => product.category === "Electronics")
  .map((product) => product.price * 2)
  .reduce((total, price) => total + price, 0);

console.log(totalElectronicsValue); // 4800
```

## 💻 Task: Product List Manager

Transform and filter a product list based on price.

### Step 1: Understanding the Task

We want to:

1. Create a list of products with names and prices
2. Filter products by price range
3. Transform the data (maybe add tax or format prices)
4. Calculate totals

### Step 2: Planning Your Approach

1. Create an array of product objects
2. Use `filter()` to find products in a price range
3. Use `map()` to transform the data
4. Use `reduce()` to calculate totals

### Step 3: Starter Code

```javascript
// Create a product list
let products = [
  { name: "Laptop", price: 1000 },
  { name: "Mouse", price: 25 },
  { name: "Keyboard", price: 75 },
  { name: "Monitor", price: 300 },
  { name: "Headphones", price: 150 },
  { name: "Webcam", price: 100 },
  { name: "Desk", price: 200 },
  { name: "Chair", price: 180 },
];

// Task 1: Find products under $100
let affordableProducts = products.filter((product) => product.price < 100);
console.log("Affordable products:", affordableProducts);

// Task 2: Add 10% tax to all products
let productsWithTax = products.map((product) => {
  return {
    name: product.name,
    price: product.price,
    priceWithTax: product.price * 1.1,
  };
});
console.log("Products with tax:", productsWithTax);

// Task 3: Calculate total value of all products
let totalValue = products.reduce((total, product) => {
  return total + product.price;
}, 0);
console.log("Total value:", totalValue);

// Task 4: Find the most expensive product
let mostExpensive = products.reduce((max, product) => {
  return product.price > max.price ? product : max;
});
console.log("Most expensive:", mostExpensive);
```

### Step 4: Test Your Code

Run your code and verify the results make sense.

### Step 5: Bonus Challenges

1. Find products between $50 and $200
2. Create a formatted price list with currency symbols
3. Calculate the average price of all products
4. Find products that contain a specific word in their name
5. Create a summary report showing count and total for each price range

## 🧠 Reflection

When would you use `reduce` instead of `map`?

**Think about:**

- What's the difference between `map`, `filter`, and `reduce`?
- When would you chain multiple array methods together?
- How do these methods help make your code more readable?
- What are the benefits of using these methods instead of loops?

**Write your answer here:**

```
[Your reflection goes here - just a few sentences about what you learned]
```

## 📖 Additional Reading

- [MDN: Array Methods](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)
- [MDN: map()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map)
- [MDN: filter()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/filter)
- [MDN: reduce()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/reduce)

## ✅ Success Criteria

- [ ] I understand what array methods are and why they're useful
- [ ] I can use `map()` to transform arrays
- [ ] I can use `filter()` to find specific items
- [ ] I can use `find()` to get the first matching item
- [ ] I can use `some()` to check if items exist
- [ ] I can use `reduce()` to combine elements
- [ ] I understand how to chain methods together
- [ ] I successfully created a product list manager
- [ ] I can choose the right method for different tasks

## 🎉 Congratulations!

You've learned powerful tools for working with arrays! These methods make your code more readable and efficient. Tomorrow we'll learn about destructuring and spread operators - modern JavaScript features that make working with objects and arrays even easier!
