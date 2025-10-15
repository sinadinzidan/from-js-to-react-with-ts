# Day 2 — Data Types & Type Conversion

## 🎯 What You'll Learn Today

- What different types of data JavaScript can store
- How to check what type of data you have
- Why JavaScript sometimes changes your data automatically
- How to control when and how data types change

## 📚 The Big Picture

Yesterday you learned about variables (the boxes). Today you'll learn about the different kinds of things you can put in those boxes. Just like you might put different things in different boxes (clothes in a dresser, food in a fridge), JavaScript has different types for different kinds of data.

## 🔍 Step-by-Step Learning

### What Are Data Types?

Data types are categories that tell JavaScript what kind of information you're working with. Think of it like labels on boxes:

- "FRAGILE" for glass items
- "PERISHABLE" for food
- "BOOKS" for reading material

JavaScript has 7 main data types:

### 1. **Numbers** - For Counting and Math

```javascript
let age = 25; // Whole number
let price = 19.99; // Decimal number
let temperature = -5; // Negative number
let bigNumber = 1000000; // Large number
```

**What you can do with numbers:**

```javascript
let a = 10;
let b = 3;
console.log(a + b); // 13 (addition)
console.log(a - b); // 7 (subtraction)
console.log(a * b); // 30 (multiplication)
console.log(a / b); // 3.333... (division)
```

### 2. **Strings** - For Text

```javascript
let name = "Sarah"; // Double quotes
let message = "Hello World"; // Single quotes
let greeting = `Hi ${name}`; // Backticks (template literals)
```

**What you can do with strings:**

```javascript
let firstName = "John";
let lastName = "Doe";
let fullName = firstName + " " + lastName; // "John Doe"
console.log("Hello " + firstName); // "Hello John"
```

### 3. **Booleans** - For True/False

```javascript
let isStudent = true; // Yes, this is true
let isWorking = false; // No, this is false
let hasLicense = true; // Yes, has a license
```

**When to use booleans:**

```javascript
let isLoggedIn = true;
let canEdit = false;
let isAdmin = true;

if (isLoggedIn) {
  console.log("Welcome back!");
}
```

### 4. **Undefined** - For "Nothing Here Yet"

```javascript
let myVariable; // undefined (no value assigned)
let another = undefined; // explicitly undefined
```

**When you get undefined:**

```javascript
let name; // undefined
console.log(name); // undefined

let person = {};
console.log(person.age); // undefined (property doesn't exist)
```

### 5. **Null** - For "Intentionally Empty"

```javascript
let emptyBox = null; // This box is intentionally empty
let noResult = null; // No result found
```

**Difference between undefined and null:**

```javascript
let notSet; // undefined - not assigned yet
let intentionallyEmpty = null; // null - assigned to be empty
```

### 6. **Symbol** - For Unique Identifiers (Advanced)

```javascript
let id = Symbol("id"); // Creates a unique identifier
```

### 7. **BigInt** - For Really Big Numbers (Advanced)

```javascript
let hugeNumber = 123456789012345678901234567890n;
```

## 🔍 Checking Data Types

### Using `typeof`

```javascript
console.log(typeof 42); // "number"
console.log(typeof "hello"); // "string"
console.log(typeof true); // "boolean"
console.log(typeof undefined); // "undefined"
console.log(typeof null); // "object" (this is weird!)
console.log(typeof {}); // "object"
console.log(typeof []); // "object"
console.log(typeof function () {}); // "function"
```

**JavaScript Quirks to Remember:**

- `typeof null` returns `"object"` (it's a bug that can't be fixed)
- `typeof []` returns `"object"` (arrays are objects)
- `typeof NaN` returns `"number"` (NaN is technically a number)

## 🔄 Type Conversion (Changing Types)

### Automatic Conversion (Type Coercion)

JavaScript sometimes changes your data automatically:

```javascript
// When you add a string and number:
console.log("5" + 3); // "53" (becomes a string!)
console.log(5 + "3"); // "53" (becomes a string!)
console.log("5" + "3"); // "53" (both strings)

// When you subtract, multiply, or divide:
console.log("5" - 3); // 2 (becomes a number)
console.log("5" * 3); // 15 (becomes a number)
console.log("5" / 3); // 1.666... (becomes a number)
```

### Manual Conversion (You Control It)

```javascript
// Convert to String
let number = 123;
let stringNumber = String(number); // "123"
let anotherWay = number.toString(); // "123"

// Convert to Number
let text = "456";
let numberFromText = Number(text); // 456
let parsedInt = parseInt("123px"); // 123 (stops at first non-number)
let parsedFloat = parseFloat("12.34"); // 12.34

// Convert to Boolean
let text2 = "hello";
let isTruthy = Boolean(text2); // true
let emptyString = "";
let isFalsy = Boolean(emptyString); // false
```

## 🎭 Truthy and Falsy Values

### Falsy Values (Treated as "false")

```javascript
false;
0 - 0;
0n;
("");
null;
undefined;
NaN;
```

### Truthy Values (Treated as "true")

Everything else is truthy, including:

```javascript
"0"        // string zero
"false"    // string "false"
[]         // empty array
{}         // empty object
function(){} // function
```

**Examples:**

```javascript
if ("hello") {
  console.log("This runs!"); // "hello" is truthy
}

if ("") {
  console.log("This doesn't run"); // "" is falsy
}

if (0) {
  console.log("This doesn't run"); // 0 is falsy
}

if (1) {
  console.log("This runs!"); // 1 is truthy
}
```

## 🚨 Special Case: NaN (Not a Number)

```javascript
let result = "hello" - 5; // NaN
console.log(result); // NaN
console.log(typeof result); // "number" (weird!)

// Checking for NaN
console.log(NaN === NaN); // false (weird!)
console.log(isNaN(NaN)); // true
console.log(isNaN("hello")); // true
console.log(Number.isNaN(NaN)); // true (better way!)
console.log(Number.isNaN("hello")); // false (better way!)
```

## 💻 Task: Input Validator

Build a function that validates user inputs by type.

### Step 1: Understanding the Task

We want to create a function that checks if a value is the type we expect it to be.

### Step 2: Planning Your Approach

1. Create a function that takes a value and expected type
2. Check what type the value actually is
3. Compare it to the expected type
4. Return true if they match, false if they don't

### Step 3: Starter Code

```javascript
function validateInput(value, expectedType) {
  // Step 1: Check what type the value actually is
  let actualType = typeof value;

  // Step 2: Handle special cases
  if (expectedType === "array" && Array.isArray(value)) {
    return true;
  }

  if (expectedType === "null" && value === null) {
    return true;
  }

  // Step 3: Compare types
  if (actualType === expectedType) {
    return true;
  } else {
    return false;
  }
}

// Test cases
console.log(validateInput("hello", "string")); // true
console.log(validateInput(123, "number")); // true
console.log(validateInput(true, "boolean")); // true
console.log(validateInput([], "array")); // true
console.log(validateInput({}, "object")); // true
console.log(validateInput(null, "null")); // true
console.log(validateInput(undefined, "undefined")); // true
console.log(validateInput("123", "number")); // false
```

### Step 4: Test Your Function

```javascript
// More test cases
console.log(validateInput(0, "number")); // true
console.log(validateInput("", "string")); // true
console.log(validateInput(false, "boolean")); // true
console.log(validateInput([1, 2, 3], "array")); // true
console.log(validateInput({ name: "John" }, "object")); // true
```

### Step 5: Bonus Challenges

1. Add support for checking if a number is an integer
2. Add support for checking if a string is empty
3. Create a function that validates multiple inputs at once

## 🧠 Reflection

What happens when you add a number to a string?

**Think about:**

- Why does JavaScript convert types automatically?
- What are the benefits and drawbacks of type coercion?
- How can you prevent unexpected type conversions?
- When might implicit conversion cause bugs in real applications?

**Write your answer here:**

```
[Your reflection goes here - just a few sentences about what you learned]
```

## 📖 Additional Reading

- [MDN: Data Types](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures)
- [MDN: Type Conversion](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Grammar_and_types#Type_conversion)

## ✅ Success Criteria

- [ ] I understand the 7 main data types in JavaScript
- [ ] I can use `typeof` to check data types
- [ ] I understand what type coercion is
- [ ] I can convert between different data types manually
- [ ] I understand truthy and falsy values
- [ ] I know how to handle `NaN` properly
- [ ] I successfully created an input validator function
- [ ] I can debug type-related issues

## 🎉 Congratulations!

You now understand the different types of data JavaScript can work with! This knowledge will help you write more reliable code and debug problems more easily. Tomorrow we'll learn about functions - reusable blocks of code that make programming much more powerful!
