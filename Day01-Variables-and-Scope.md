# Day 1 — Variables & Scope

## 🎯 What You'll Learn Today

- What variables are and why we need them
- How to create variables in JavaScript
- The difference between `var`, `let`, and `const`
- What "scope" means and why it matters

## 📚 The Big Picture

Variables are like labeled boxes where you store information. Just like you might put "apples" in a box labeled "fruits", you put data in variables with names like "userName" or "age".

## 🔍 Step-by-Step Learning

### What Are Variables?

Think of variables as containers that hold information. In JavaScript, you can store:

- Text (like "Hello World")
- Numbers (like 42 or 3.14)
- True/false values
- And much more!

### Creating Your First Variable

#### Method 1: `var` (The Old Way)

```javascript
var myName = "Sarah";
var myAge = 25;
var isStudent = true;
```

**What this means:**

- `var` tells JavaScript "I'm creating a new variable"
- `myName` is the name of the variable (you choose this)
- `=` means "store this value in the variable"
- `"Sarah"` is the value being stored

#### Method 2: `let` (The Modern Way)

```javascript
let myName = "Sarah";
let myAge = 25;
let isStudent = true;
```

**What this means:**

- `let` also creates a variable, but with better rules
- Everything else works the same as `var`

#### Method 3: `const` (For Things That Don't Change)

```javascript
const myName = "Sarah";
const myAge = 25;
const isStudent = true;
```

**What this means:**

- `const` creates a variable that can't be changed later
- Once you set it, it stays the same forever

### Understanding the Differences

#### `var` - The Flexible One

```javascript
var favoriteColor = "blue";
favoriteColor = "red"; // ✅ Can change the value
var favoriteColor = "green"; // ✅ Can even create it again (confusing!)
```

#### `let` - The Smart One

```javascript
let favoriteColor = "blue";
favoriteColor = "red"; // ✅ Can change the value
let favoriteColor = "green"; // ❌ Error! Can't create it again
```

#### `const` - The Permanent One

```javascript
const favoriteColor = "blue";
favoriteColor = "red"; // ❌ Error! Can't change it
const favoriteColor = "green"; // ❌ Error! Can't create it again
```

### What is "Scope"?

Scope is like asking "Where can I see this variable?" Think of it like rooms in a house:

```javascript
// This is like the living room - everyone can see it
var globalVariable = "I'm in the living room";

function myFunction() {
  // This is like a bedroom - only this function can see it
  var bedroomVariable = "I'm in the bedroom";

  console.log(globalVariable); // ✅ Can see the living room
  console.log(bedroomVariable); // ✅ Can see the bedroom
}

console.log(globalVariable); // ✅ Can see the living room
console.log(bedroomVariable); // ❌ Can't see the bedroom!
```

### Block Scope (The Important Difference)

#### `var` - Function Scoped

```javascript
function example() {
  if (true) {
    var insideBlock = "I'm inside the if block";
  }

  console.log(insideBlock); // ✅ Works! var ignores block boundaries
}
```

#### `let` and `const` - Block Scoped

```javascript
function example() {
  if (true) {
    let insideBlock = "I'm inside the if block";
    const alsoInside = "Me too!";
  }

  console.log(insideBlock); // ❌ Error! let respects block boundaries
  console.log(alsoInside); // ❌ Error! const respects block boundaries
}
```

### Hoisting (The Weird Part)

JavaScript has a strange behavior called "hoisting". It's like JavaScript reads your code twice:

```javascript
// What you write:
console.log(myVariable); // undefined (not an error!)
var myVariable = "Hello";

// What JavaScript actually does:
var myVariable; // Moves this to the top
console.log(myVariable); // undefined
myVariable = "Hello";
```

**With `let` and `const`:**

```javascript
console.log(myVariable); // ❌ Error! Can't use before creating
let myVariable = "Hello";
```

## 💻 Task: Vowel Counter

Write a script that counts vowels in a string.

### Step 1: Understanding the Task

We want to count how many vowels (a, e, i, o, u) are in a word or sentence.

### Step 2: Planning Your Approach

1. Create a function that takes a string
2. Look at each letter in the string
3. Check if it's a vowel
4. Count the vowels
5. Return the count

### Step 3: Starter Code

```javascript
// Your function here
function countVowels(text) {
  // Step 1: Create a variable to store the count
  let vowelCount = 0;

  // Step 2: Look at each letter (we'll learn loops tomorrow!)
  // For now, let's just check the first letter
  let firstLetter = text[0];

  // Step 3: Check if it's a vowel
  if (
    firstLetter === "a" ||
    firstLetter === "e" ||
    firstLetter === "i" ||
    firstLetter === "o" ||
    firstLetter === "u"
  ) {
    vowelCount = vowelCount + 1;
  }

  // Step 4: Return the count
  return vowelCount;
}

// Test with one word first
console.log(countVowels("apple")); // Should show 1 (just the 'a')
```

### Step 4: Test Cases

```javascript
// Test cases
console.log(countVowels("Hello World")); // Should output: 3
console.log(countVowels("JavaScript")); // Should output: 3
console.log(countVowels("AEIOU")); // Should output: 5
console.log(countVowels("xyz")); // Should output: 0
```

### Step 5: Bonus Challenges (Try These Later)

1. Make it work for uppercase letters too
2. Count all letters, not just the first one
3. Handle empty strings
4. Count each vowel separately

## 🧠 Reflection

Why does `var` behave differently inside functions vs. blocks?

**Think about:**

- What happens when you declare `var` inside an `if` block?
- How does this differ from `let` and `const`?
- What problems could this cause in real applications?
- Why do you think `let` and `const` were introduced?

**Write your answer here:**

```
[Your reflection goes here - just a few sentences about what you learned]
```

## 📖 Additional Reading

- [MDN: var](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/var)
- [MDN: let](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/let)
- [MDN: const](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/const)

## ✅ Success Criteria

- [ ] I understand what variables are
- [ ] I can create variables using `var`, `let`, and `const`
- [ ] I know the difference between the three ways to create variables
- [ ] I understand what scope means
- [ ] I can explain why `let` and `const` are better than `var`
- [ ] I successfully created a vowel counter function
- [ ] I can debug simple variable-related issues

## 🎉 Congratulations!

You've learned the foundation of JavaScript programming! Variables are the building blocks of everything else you'll learn. Tomorrow we'll learn about different types of data you can store in these variables.
