# Day 8 — Modules & Imports

## 🎯 What You'll Learn Today

- What modules are and why they're important
- How to split your code into separate files
- How to export functions and variables from modules
- How to import and use code from other modules
- How to organize your code for better maintainability

## 📚 The Big Picture

Yesterday you learned about DOM manipulation. Today you'll learn about modules - a way to organize your JavaScript code into separate files. Think of modules like different chapters in a book, where each chapter (file) has a specific purpose and can be referenced by other chapters.

## 🔍 Step-by-Step Learning

### What Are Modules?

Modules are separate JavaScript files that contain related code. They help you:

- **Organize code**: Keep related functions together
- **Reuse code**: Use the same functions in different files
- **Avoid conflicts**: Prevent variable names from clashing
- **Maintain code**: Easier to find and fix problems

**Real-world analogy:** A library system

- Each book (module) has a specific topic
- You can borrow (import) specific books you need
- Books can reference (import) other books
- The library (your project) organizes everything

## 📤 Exporting from Modules

### Named Exports

```javascript
// math.js
export function add(a, b) {
  return a + b;
}

export function subtract(a, b) {
  return a - b;
}

export function multiply(a, b) {
  return a * b;
}

export function divide(a, b) {
  return b !== 0 ? a / b : "Cannot divide by zero";
}

// Export a constant
export const PI = 3.14159;
```

### Default Export

```javascript
// calculator.js
function Calculator() {
  this.add = function (a, b) {
    return a + b;
  };

  this.subtract = function (a, b) {
    return a - b;
  };
}

// Default export (only one per file)
export default Calculator;
```

### Mixed Exports

```javascript
// utils.js
// Named exports
export function formatDate(date) {
  return date.toLocaleDateString();
}

export function formatCurrency(amount) {
  return `$${amount.toFixed(2)}`;
}

// Default export
export default function log(message) {
  console.log(`[LOG] ${new Date().toISOString()}: ${message}`);
}
```

## 📥 Importing from Modules

### Importing Named Exports

```javascript
// main.js
import { add, subtract, multiply, divide, PI } from "./math.js";

console.log(add(5, 3)); // 8
console.log(subtract(10, 4)); // 6
console.log(PI); // 3.14159
```

### Importing with Different Names

```javascript
// main.js
import { add as addition, subtract as subtraction } from "./math.js";

console.log(addition(5, 3)); // 8
console.log(subtraction(10, 4)); // 6
```

### Importing Everything

```javascript
// main.js
import * as MathUtils from "./math.js";

console.log(MathUtils.add(5, 3)); // 8
console.log(MathUtils.PI); // 3.14159
```

### Importing Default Exports

```javascript
// main.js
import Calculator from "./calculator.js";

let calc = new Calculator();
console.log(calc.add(5, 3)); // 8
```

### Mixed Imports

```javascript
// main.js
import log, { formatDate, formatCurrency } from "./utils.js";

log("Application started");
console.log(formatDate(new Date()));
console.log(formatCurrency(19.99));
```

## 🗂️ File Organization

### Project Structure

```
my-project/
├── index.html
├── main.js
├── modules/
│   ├── math.js
│   ├── calculator.js
│   ├── utils.js
│   └── dom-helpers.js
└── styles/
    └── style.css
```

### HTML Setup

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>My Module Project</title>
  </head>
  <body>
    <h1>Module Example</h1>
    <div id="output"></div>

    <!-- Important: type="module" -->
    <script type="module" src="main.js"></script>
  </body>
</html>
```

## 🔧 Practical Examples

### Example 1: Math Module

```javascript
// modules/math.js
export function add(a, b) {
  return a + b;
}

export function subtract(a, b) {
  return a - b;
}

export function multiply(a, b) {
  return a * b;
}

export function divide(a, b) {
  if (b === 0) {
    throw new Error("Cannot divide by zero");
  }
  return a / b;
}

export const PI = 3.14159;
export const E = 2.71828;
```

### Example 2: DOM Helpers Module

```javascript
// modules/dom-helpers.js
export function createElement(tag, text, className) {
  let element = document.createElement(tag);
  if (text) element.textContent = text;
  if (className) element.className = className;
  return element;
}

export function addClickHandler(element, handler) {
  element.addEventListener("click", handler);
}

export function showElement(element) {
  element.style.display = "block";
}

export function hideElement(element) {
  element.style.display = "none";
}
```

### Example 3: Using the Modules

```javascript
// main.js
import { add, subtract, multiply, divide, PI } from "./modules/math.js";
import {
  createElement,
  addClickHandler,
  showElement,
} from "./modules/dom-helpers.js";

// Use math functions
let result = add(10, 5);
console.log("10 + 5 =", result);

// Use DOM helpers
let button = createElement("button", "Click me", "my-button");
let output = createElement("div", "", "output");

addClickHandler(button, function () {
  let randomNum = Math.floor(Math.random() * 100);
  output.textContent = `Random number: ${randomNum}`;
});

document.body.appendChild(button);
document.body.appendChild(output);
```

## 💻 Task: Module-Based Calculator

Create two modules — one for math operations, one for logging — and import them.

### Step 1: Understanding the Task

We want to create:

1. A math module with calculator functions
2. A logging module for tracking operations
3. A main file that uses both modules
4. A simple HTML interface

### Step 2: Project Structure

Create these files:

```
calculator-project/
├── index.html
├── main.js
├── modules/
│   ├── math.js
│   └── logger.js
└── styles.css
```

### Step 3: Math Module

Create `modules/math.js`:

```javascript
// modules/math.js
export function add(a, b) {
  return a + b;
}

export function subtract(a, b) {
  return a - b;
}

export function multiply(a, b) {
  return a * b;
}

export function divide(a, b) {
  if (b === 0) {
    throw new Error("Cannot divide by zero");
  }
  return a / b;
}

export function power(base, exponent) {
  return Math.pow(base, exponent);
}

export function squareRoot(number) {
  if (number < 0) {
    throw new Error("Cannot calculate square root of negative number");
  }
  return Math.sqrt(number);
}
```

### Step 4: Logger Module

Create `modules/logger.js`:

```javascript
// modules/logger.js
class Logger {
  constructor() {
    this.logs = [];
  }

  log(operation, a, b, result) {
    let timestamp = new Date().toISOString();
    let logEntry = {
      timestamp,
      operation,
      operands: [a, b],
      result,
    };

    this.logs.push(logEntry);
    console.log(`[${timestamp}] ${operation}(${a}, ${b}) = ${result}`);
  }

  getLogs() {
    return this.logs;
  }

  clearLogs() {
    this.logs = [];
    console.log("Logs cleared");
  }

  getLogCount() {
    return this.logs.length;
  }
}

// Export a single instance
export default new Logger();
```

### Step 5: Main File

Create `main.js`:

```javascript
// main.js
import {
  add,
  subtract,
  multiply,
  divide,
  power,
  squareRoot,
} from "./modules/math.js";
import logger from "./modules/logger.js";

// Test the math functions
function testCalculator() {
  console.log("=== Calculator Tests ===");

  try {
    // Test addition
    let sum = add(10, 5);
    logger.log("add", 10, 5, sum);

    // Test subtraction
    let difference = subtract(10, 3);
    logger.log("subtract", 10, 3, difference);

    // Test multiplication
    let product = multiply(4, 7);
    logger.log("multiply", 4, 7, product);

    // Test division
    let quotient = divide(20, 4);
    logger.log("divide", 20, 4, quotient);

    // Test power
    let powerResult = power(2, 3);
    logger.log("power", 2, 3, powerResult);

    // Test square root
    let sqrtResult = squareRoot(16);
    logger.log("squareRoot", 16, null, sqrtResult);

    // Test error handling
    try {
      divide(10, 0);
    } catch (error) {
      console.log("Caught error:", error.message);
    }
  } catch (error) {
    console.error("Calculator error:", error.message);
  }

  console.log(`\nTotal operations logged: ${logger.getLogCount()}`);
}

// Run the tests when the page loads
document.addEventListener("DOMContentLoaded", testCalculator);
```

### Step 6: HTML File

Create `index.html`:

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Module Calculator</title>
    <style>
      body {
        font-family: Arial, sans-serif;
        max-width: 800px;
        margin: 0 auto;
        padding: 20px;
      }
      .container {
        background-color: #f5f5f5;
        padding: 20px;
        border-radius: 10px;
        margin-bottom: 20px;
      }
      h1 {
        color: #333;
        text-align: center;
      }
      .output {
        background-color: #000;
        color: #0f0;
        padding: 15px;
        border-radius: 5px;
        font-family: monospace;
        min-height: 200px;
        overflow-y: auto;
      }
    </style>
  </head>
  <body>
    <div class="container">
      <h1>Module-Based Calculator</h1>
      <p>Open the browser console to see the calculator in action!</p>
      <div class="output" id="output">
        <p>Check the browser console for calculator results...</p>
      </div>
    </div>

    <script type="module" src="main.js"></script>
  </body>
</html>
```

### Step 7: Test Your Modules

1. Open `index.html` in your browser
2. Open the browser console (F12)
3. You should see the calculator operations and logging

### Step 8: Bonus Challenges

1. Add a user interface with buttons for each operation
2. Create a history module to store calculation history
3. Add input validation to the math functions
4. Create a configuration module for calculator settings
5. Add unit tests for your math functions

## 🧠 Reflection

Why do we use default exports vs. named exports?

**Think about:**

- When would you use a default export vs. named exports?
- How do modules help organize large codebases?
- What are the benefits of separating code into different files?
- How do modules prevent naming conflicts?

**Write your answer here:**

```
[Your reflection goes here - just a few sentences about what you learned]
```

## 📖 Additional Reading

- [MDN: JavaScript Modules](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules)
- [MDN: import](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/import)
- [MDN: export](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/export)

## ✅ Success Criteria

- [ ] I understand what modules are and why they're useful
- [ ] I can create modules with named exports
- [ ] I can create modules with default exports
- [ ] I can import and use functions from other modules
- [ ] I understand the difference between default and named exports
- [ ] I can organize my code into separate files
- [ ] I successfully created a module-based calculator
- [ ] I can debug module import/export issues
- [ ] I understand how modules help with code organization

## 🎉 Congratulations!

You've learned how to organize your JavaScript code into modules! This is essential for building larger applications. Tomorrow we'll learn about Promises and async/await - how to handle asynchronous operations like fetching data from the internet!
