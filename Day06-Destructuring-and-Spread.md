# Day 6 — Destructuring & Spread

## 🎯 What You'll Learn Today

- What destructuring is and why it's useful
- How to extract values from objects and arrays
- What the spread operator does
- How to combine and copy data easily
- Modern JavaScript syntax that makes code cleaner

## 📚 The Big Picture

Yesterday you learned powerful array methods. Today you'll learn about destructuring and spread operators - modern JavaScript features that make working with objects and arrays much cleaner and easier. Think of destructuring like unpacking a suitcase, and spread like copying and combining things.

## 🔍 Step-by-Step Learning

### What Is Destructuring?

Destructuring is a way to extract values from objects and arrays and assign them to variables in a single line. It's like unpacking a box and putting each item in its own labeled container.

**Real-world analogy:** Unpacking a grocery bag

- Instead of: `let apple = bag.apple; let banana = bag.banana;`
- You can do: `let { apple, banana } = bag;`

## 📦 Object Destructuring

### Basic Object Destructuring

```javascript
let person = {
  name: "Sarah Johnson",
  age: 25,
  city: "New York",
  isStudent: true,
};

// Old way (verbose):
let name = person.name;
let age = person.age;
let city = person.city;

// New way (destructuring):
let { name, age, city } = person;

console.log(name); // "Sarah Johnson"
console.log(age); // 25
console.log(city); // "New York"
```

### Destructuring with Different Variable Names

```javascript
let person = {
  name: "Sarah Johnson",
  age: 25,
  city: "New York",
};

// Extract 'name' but call the variable 'fullName'
let { name: fullName, age: userAge } = person;

console.log(fullName); // "Sarah Johnson"
console.log(userAge); // 25
```

### Destructuring with Default Values

```javascript
let person = {
  name: "Sarah Johnson",
  age: 25,
  // city is missing
};

// Provide default value if property doesn't exist
let { name, age, city = "Unknown" } = person;

console.log(name); // "Sarah Johnson"
console.log(age); // 25
console.log(city); // "Unknown"
```

### Destructuring Nested Objects

```javascript
let user = {
  name: "John Doe",
  address: {
    street: "123 Main St",
    city: "New York",
    country: "USA",
  },
};

// Extract nested properties
let {
  name,
  address: { street, city },
} = user;

console.log(name); // "John Doe"
console.log(street); // "123 Main St"
console.log(city); // "New York"
```

## 📋 Array Destructuring

### Basic Array Destructuring

```javascript
let colors = ["red", "green", "blue"];

// Old way:
let firstColor = colors[0];
let secondColor = colors[1];
let thirdColor = colors[2];

// New way (destructuring):
let [firstColor, secondColor, thirdColor] = colors;

console.log(firstColor); // "red"
console.log(secondColor); // "green"
console.log(thirdColor); // "blue"
```

### Skipping Elements

```javascript
let colors = ["red", "green", "blue", "yellow", "purple"];

// Skip the second element
let [first, , third, fourth] = colors;

console.log(first); // "red"
console.log(third); // "blue"
console.log(fourth); // "yellow"
```

### Destructuring with Rest Operator

```javascript
let numbers = [1, 2, 3, 4, 5];

// Get first two numbers, put the rest in an array
let [first, second, ...rest] = numbers;

console.log(first); // 1
console.log(second); // 2
console.log(rest); // [3, 4, 5]
```

### Swapping Variables

```javascript
let a = 10;
let b = 20;

// Old way (needs a temporary variable):
let temp = a;
a = b;
b = temp;

// New way (destructuring):
[a, b] = [b, a];

console.log(a); // 20
console.log(b); // 10
```

## 🌊 Spread Operator

The spread operator (`...`) allows you to expand arrays and objects into individual elements.

### Spreading Arrays

```javascript
let fruits = ["apple", "banana"];
let vegetables = ["carrot", "broccoli"];

// Combine arrays
let allFood = [...fruits, ...vegetables];
console.log(allFood); // ["apple", "banana", "carrot", "broccoli"]

// Add more items
let moreFood = [...fruits, "orange", ...vegetables, "spinach"];
console.log(moreFood); // ["apple", "banana", "orange", "carrot", "broccoli", "spinach"]
```

### Copying Arrays

```javascript
let originalArray = [1, 2, 3, 4, 5];

// Create a copy (not a reference)
let copyArray = [...originalArray];

copyArray.push(6);
console.log(originalArray); // [1, 2, 3, 4, 5] (unchanged)
console.log(copyArray); // [1, 2, 3, 4, 5, 6]
```

### Spreading Objects

```javascript
let person = {
  name: "Sarah",
  age: 25,
};

let address = {
  city: "New York",
  country: "USA",
};

// Combine objects
let userProfile = { ...person, ...address };
console.log(userProfile);
// { name: "Sarah", age: 25, city: "New York", country: "USA" }
```

### Updating Objects

```javascript
let user = {
  name: "John",
  age: 30,
  city: "Boston",
};

// Update age without changing the original
let updatedUser = { ...user, age: 31 };
console.log(updatedUser); // { name: "John", age: 31, city: "Boston" }
console.log(user); // { name: "John", age: 30, city: "Boston" } (unchanged)
```

## 🔄 Rest Operator

The rest operator (`...`) collects remaining elements into an array or object.

### Rest in Arrays

```javascript
function sum(...numbers) {
  return numbers.reduce((total, num) => total + num, 0);
}

console.log(sum(1, 2, 3)); // 6
console.log(sum(1, 2, 3, 4, 5)); // 15
```

### Rest in Objects

```javascript
let user = {
  name: "Sarah",
  age: 25,
  city: "New York",
  country: "USA",
  isStudent: true,
};

// Extract name and age, collect the rest
let { name, age, ...otherInfo } = user;

console.log(name); // "Sarah"
console.log(age); // 25
console.log(otherInfo); // { city: "New York", country: "USA", isStudent: true }
```

## 💻 Task: User Data Merger

Merge two user arrays and destructure nested data.

### Step 1: Understanding the Task

We want to:

1. Create two arrays of user objects
2. Merge them using the spread operator
3. Use destructuring to extract and display specific information
4. Practice with nested data structures

### Step 2: Planning Your Approach

1. Create two arrays of users
2. Merge them using spread operator
3. Use destructuring to extract data
4. Display formatted information

### Step 3: Starter Code

```javascript
// First array of users
let users1 = [
  {
    id: 1,
    name: "Sarah Johnson",
    age: 25,
    address: {
      city: "New York",
      country: "USA",
    },
    hobbies: ["reading", "swimming"],
  },
  {
    id: 2,
    name: "Mike Smith",
    age: 30,
    address: {
      city: "Los Angeles",
      country: "USA",
    },
    hobbies: ["gaming", "cooking"],
  },
];

// Second array of users
let users2 = [
  {
    id: 3,
    name: "Lisa Brown",
    age: 22,
    address: {
      city: "Chicago",
      country: "USA",
    },
    hobbies: ["painting", "dancing"],
  },
  {
    id: 4,
    name: "David Wilson",
    age: 28,
    address: {
      city: "Boston",
      country: "USA",
    },
    hobbies: ["hiking", "photography"],
  },
];

// Task 1: Merge the arrays using spread operator
let allUsers = [...users1, ...users2];
console.log("Total users:", allUsers.length);

// Task 2: Destructure and display user information
allUsers.forEach((user, index) => {
  // Destructure the user object
  let { name, age, address, hobbies } = user;

  // Destructure the address
  let { city, country } = address;

  // Destructure hobbies (get first two)
  let [firstHobby, secondHobby] = hobbies;

  console.log(`User ${index + 1}:`);
  console.log(`Name: ${name}`);
  console.log(`Age: ${age}`);
  console.log(`Location: ${city}, ${country}`);
  console.log(`Hobbies: ${firstHobby}, ${secondHobby}`);
  console.log("---");
});
```

### Step 4: Test Your Code

Run your code and verify the output shows all users with their information properly extracted.

### Step 5: Bonus Challenges

1. Create a function that takes a user object and returns a formatted string using destructuring
2. Find users from a specific city using destructuring
3. Create a new array with only names and ages using destructuring and map
4. Use rest operator to collect all hobbies from all users
5. Create a function that merges user objects with default values

## 🧠 Reflection

What's the difference between spread and rest operators?

**Think about:**

- When would you use destructuring instead of dot notation?
- How does the spread operator help with copying data?
- What are the benefits of using these modern JavaScript features?
- When might destructuring make your code harder to read?

**Write your answer here:**

```
[Your reflection goes here - just a few sentences about what you learned]
```

## 📖 Additional Reading

- [MDN: Destructuring Assignment](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment)
- [MDN: Spread Syntax](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_syntax)
- [MDN: Rest Parameters](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/rest_parameters)

## ✅ Success Criteria

- [ ] I understand what destructuring is and why it's useful
- [ ] I can destructure objects to extract properties
- [ ] I can destructure arrays to extract elements
- [ ] I understand how to use default values in destructuring
- [ ] I can use the spread operator to combine arrays and objects
- [ ] I understand the difference between spread and rest operators
- [ ] I can use destructuring with nested data structures
- [ ] I successfully created a user data merger
- [ ] I can choose when to use these modern features

## 🎉 Congratulations!

You've learned modern JavaScript features that make your code cleaner and more readable! Destructuring and spread operators are used everywhere in modern JavaScript development. Tomorrow we'll learn about DOM manipulation - how to make web pages interactive by controlling HTML elements with JavaScript!
