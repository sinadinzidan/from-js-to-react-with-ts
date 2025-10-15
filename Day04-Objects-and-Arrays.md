# Day 4 — Objects & Arrays

## 🎯 What You'll Learn Today

- What objects are and how to create them
- What arrays are and how to use them
- How to store and retrieve data from objects and arrays
- How to loop through arrays to work with multiple items
- The difference between objects and arrays

## 📚 The Big Picture

Yesterday you learned about functions (recipes). Today you'll learn about objects and arrays (containers for multiple pieces of data). Think of objects like a filing cabinet with labeled folders, and arrays like a numbered list.

## 🔍 Step-by-Step Learning

### What Are Objects?

Objects are like containers that store related information together. Each piece of information has a name (called a "key") and a value.

**Real-world analogy:** A person's ID card

- Name: "Sarah Johnson"
- Age: 25
- City: "New York"
- Student: true

### Creating Objects

#### Method 1: Object Literal (Most Common)

```javascript
let person = {
  name: "Sarah Johnson",
  age: 25,
  city: "New York",
  isStudent: true,
};
```

**What this means:**

- `let person` creates a variable called "person"
- `{}` creates an object
- `name: "Sarah Johnson"` stores "Sarah Johnson" with the key "name"
- Each property is separated by a comma

#### Method 2: Using the `new` Keyword

```javascript
let person = new Object();
person.name = "Sarah Johnson";
person.age = 25;
person.city = "New York";
person.isStudent = true;
```

### Accessing Object Properties

#### Dot Notation (Most Common)

```javascript
let person = {
  name: "Sarah Johnson",
  age: 25,
  city: "New York",
};

console.log(person.name); // "Sarah Johnson"
console.log(person.age); // 25
console.log(person.city); // "New York"
```

#### Bracket Notation (Useful for Dynamic Keys)

```javascript
let person = {
  name: "Sarah Johnson",
  age: 25,
};

console.log(person["name"]); // "Sarah Johnson"
console.log(person["age"]); // 25

// Useful when the key is stored in a variable
let key = "name";
console.log(person[key]); // "Sarah Johnson"
```

### Modifying Objects

```javascript
let person = {
  name: "Sarah Johnson",
  age: 25,
};

// Change existing property
person.age = 26;

// Add new property
person.city = "New York";

// Remove property
delete person.age;

console.log(person); // { name: "Sarah Johnson", city: "New York" }
```

## 📋 What Are Arrays?

Arrays are like numbered lists that store multiple items in order. Each item has a position number (called an "index") starting from 0.

**Real-world analogy:** A shopping list

- Position 0: "Milk"
- Position 1: "Bread"
- Position 2: "Eggs"
- Position 3: "Butter"

### Creating Arrays

#### Method 1: Array Literal (Most Common)

```javascript
let shoppingList = ["Milk", "Bread", "Eggs", "Butter"];
let numbers = [1, 2, 3, 4, 5];
let mixed = ["Hello", 42, true, null];
```

#### Method 2: Using the `new` Keyword

```javascript
let shoppingList = new Array("Milk", "Bread", "Eggs", "Butter");
let emptyArray = new Array(3); // Creates array with 3 empty slots
```

### Accessing Array Elements

```javascript
let shoppingList = ["Milk", "Bread", "Eggs", "Butter"];

console.log(shoppingList[0]); // "Milk" (first item)
console.log(shoppingList[1]); // "Bread" (second item)
console.log(shoppingList[2]); // "Eggs" (third item)
console.log(shoppingList[3]); // "Butter" (fourth item)
```

**Important:** Array positions start at 0, not 1!

### Modifying Arrays

```javascript
let shoppingList = ["Milk", "Bread", "Eggs"];

// Change an existing item
shoppingList[1] = "Whole Wheat Bread";

// Add items to the end
shoppingList.push("Butter");
shoppingList.push("Cheese");

// Remove the last item
shoppingList.pop();

// Add items to the beginning
shoppingList.unshift("Apples");

// Remove the first item
shoppingList.shift();

console.log(shoppingList);
```

### Array Properties and Methods

```javascript
let fruits = ["Apple", "Banana", "Orange"];

// Get the length (number of items)
console.log(fruits.length); // 3

// Check if array includes an item
console.log(fruits.includes("Apple")); // true
console.log(fruits.includes("Grape")); // false

// Find the position of an item
console.log(fruits.indexOf("Banana")); // 1
console.log(fruits.indexOf("Grape")); // -1 (not found)
```

## 🔄 Looping Through Arrays

### For Loop (Traditional Way)

```javascript
let fruits = ["Apple", "Banana", "Orange"];

for (let i = 0; i < fruits.length; i++) {
  console.log(fruits[i]);
}
// Prints:
// Apple
// Banana
// Orange
```

### For...of Loop (Modern Way)

```javascript
let fruits = ["Apple", "Banana", "Orange"];

for (let fruit of fruits) {
  console.log(fruit);
}
// Prints:
// Apple
// Banana
// Orange
```

### ForEach Method (Functional Way)

```javascript
let fruits = ["Apple", "Banana", "Orange"];

fruits.forEach(function (fruit) {
  console.log(fruit);
});
// Prints:
// Apple
// Banana
// Orange
```

## 🆚 Objects vs Arrays

### When to Use Objects

Use objects when you want to store related information with named properties:

```javascript
let student = {
  name: "John Doe",
  age: 20,
  grade: "A",
  subjects: ["Math", "Science", "English"],
};
```

### When to Use Arrays

Use arrays when you want to store a list of similar items:

```javascript
let students = ["John", "Sarah", "Mike", "Lisa"];
let grades = [85, 92, 78, 96];
```

## 💻 Task: User Data Manager

Create an array of users and display formatted information about each user.

### Step 1: Understanding the Task

We want to:

1. Create an array of user objects
2. Each user should have properties like name, age, city, etc.
3. Loop through the array and display information about each user

### Step 2: Planning Your Approach

1. Create an array of user objects
2. Use a loop to go through each user
3. Display formatted information for each user

### Step 3: Starter Code

```javascript
// Create an array of user objects
let users = [
  {
    name: "Sarah Johnson",
    age: 25,
    city: "New York",
    isStudent: true,
  },
  {
    name: "Mike Smith",
    age: 30,
    city: "Los Angeles",
    isStudent: false,
  },
  {
    name: "Lisa Brown",
    age: 22,
    city: "Chicago",
    isStudent: true,
  },
];

// Loop through users and display information
for (let i = 0; i < users.length; i++) {
  let user = users[i];
  console.log("User " + (i + 1) + ":");
  console.log("Name: " + user.name);
  console.log("Age: " + user.age);
  console.log("City: " + user.city);
  console.log("Student: " + user.isStudent);
  console.log("---");
}
```

### Step 4: Test Your Code

Run your code and you should see:

```
User 1:
Name: Sarah Johnson
Age: 25
City: New York
Student: true
---
User 2:
Name: Mike Smith
Age: 30
City: Los Angeles
Student: false
---
User 3:
Name: Lisa Brown
Age: 22
City: Chicago
Student: true
---
```

### Step 5: Bonus Challenges

1. Add more properties to each user (email, phone, etc.)
2. Use a for...of loop instead of a traditional for loop
3. Create a function that takes a user object and returns a formatted string
4. Add a property to count how many users are students
5. Find the oldest and youngest users

## 🧠 Reflection

Why is object key order not guaranteed in JavaScript?

**Think about:**

- How do objects store data differently from arrays?
- When would you choose an object over an array?
- What are the benefits of using loops with arrays?
- How do you decide what properties to include in an object?

**Write your answer here:**

```
[Your reflection goes here - just a few sentences about what you learned]
```

## 📖 Additional Reading

- [MDN: Objects](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Working_with_Objects)
- [MDN: Arrays](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Indexed_collections)

## ✅ Success Criteria

- [ ] I understand what objects are and how to create them
- [ ] I understand what arrays are and how to create them
- [ ] I can access and modify object properties
- [ ] I can access and modify array elements
- [ ] I understand how array indexing works (starting from 0)
- [ ] I can loop through arrays using different methods
- [ ] I know when to use objects vs arrays
- [ ] I successfully created a user data manager
- [ ] I can debug object and array-related issues

## 🎉 Congratulations!

You've learned how to store and organize multiple pieces of data! Objects and arrays are essential for building real applications. Tomorrow we'll learn about powerful array methods that make working with lists of data much easier!
