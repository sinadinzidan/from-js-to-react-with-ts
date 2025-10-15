# Day 14 — Function Typing

## 🎯 What You'll Learn Today

- How to type function parameters and return values
- How to create function type definitions
- How to use optional and default parameters
- How to work with function overloads
- How to type arrow functions and callbacks

## 📚 The Big Picture

Yesterday you learned about interfaces and type aliases. Today you'll learn about function typing - how to specify exactly what types of data your functions expect and what they return. Think of function typing like a contract: it clearly states what inputs are expected and what output will be provided.

## 🔍 Step-by-Step Learning

### What Is Function Typing?

Function typing in TypeScript allows you to specify:

- **Parameter types**: What types of data the function expects
- **Return types**: What type of data the function will return
- **Optional parameters**: Parameters that may or may not be provided
- **Default parameters**: Parameters with default values

**Real-world analogy:** A vending machine

- The machine expects specific inputs (coins, buttons)
- It promises specific outputs (snacks, drinks)
- Function typing works the same way for your code

## 📝 Basic Function Typing

### Simple Function Types

```typescript
// Function with typed parameters and return type
function add(a: number, b: number): number {
  return a + b;
}

function greet(name: string): string {
  return `Hello, ${name}!`;
}

function isAdult(age: number): boolean {
  return age >= 18;
}

// Arrow functions with types
const multiply = (a: number, b: number): number => {
  return a * b;
};

const sayGoodbye = (name: string): string => `Goodbye, ${name}!`;

// Function that doesn't return anything
function logMessage(message: string): void {
  console.log(message);
}
```

### Function Type Definitions

```typescript
// Define a function type
type MathOperation = (a: number, b: number) => number;

// Use the function type
const add: MathOperation = (a, b) => a + b;
const subtract: MathOperation = (a, b) => a - b;
const multiply: MathOperation = (a, b) => a * b;
const divide: MathOperation = (a, b) => (b !== 0 ? a / b : 0);

// Function type for callbacks
type Callback = (result: string) => void;

function processData(data: string, callback: Callback): void {
  const processedData = data.toUpperCase();
  callback(processedData);
}

processData("hello world", (result) => {
  console.log(result); // "HELLO WORLD"
});
```

## 🔧 Advanced Function Typing

### Optional Parameters

```typescript
// Optional parameter with ?
function createUser(name: string, age?: number): string {
  if (age) {
    return `User: ${name}, Age: ${age}`;
  } else {
    return `User: ${name}`;
  }
}

console.log(createUser("Alice")); // "User: Alice"
console.log(createUser("Bob", 25)); // "User: Bob, Age: 25"

// Multiple optional parameters
function buildUrl(base: string, path?: string, query?: string): string {
  let url = base;
  if (path) url += `/${path}`;
  if (query) url += `?${query}`;
  return url;
}

console.log(buildUrl("https://api.example.com")); // "https://api.example.com"
console.log(buildUrl("https://api.example.com", "users")); // "https://api.example.com/users"
console.log(buildUrl("https://api.example.com", "users", "page=1")); // "https://api.example.com/users?page=1"
```

### Default Parameters

```typescript
// Default parameter values
function greetUser(name: string, greeting: string = "Hello"): string {
  return `${greeting}, ${name}!`;
}

function createTimer(
  duration: number = 1000,
  callback: () => void = () => {}
): void {
  setTimeout(callback, duration);
}

console.log(greetUser("Alice")); // "Hello, Alice!"
console.log(greetUser("Bob", "Hi")); // "Hi, Bob!"

// Default parameters with other types
function formatNumber(num: number, decimals: number = 2): string {
  return num.toFixed(decimals);
}

console.log(formatNumber(3.14159)); // "3.14"
console.log(formatNumber(3.14159, 4)); // "3.1416"
```

### Rest Parameters

```typescript
// Rest parameters (collect remaining arguments)
function sum(...numbers: number[]): number {
  return numbers.reduce((total, num) => total + num, 0);
}

function createMessage(prefix: string, ...words: string[]): string {
  return `${prefix}: ${words.join(" ")}`;
}

console.log(sum(1, 2, 3, 4, 5)); // 15
console.log(sum(10, 20)); // 30
console.log(createMessage("Info", "This", "is", "a", "message")); // "Info: This is a message"
```

## 🎯 Function Overloads

Function overloads allow you to define multiple function signatures for the same function.

```typescript
// Function overloads
function processValue(value: string): string;
function processValue(value: number): number;
function processValue(value: boolean): string;
function processValue(value: string | number | boolean): string | number {
  if (typeof value === "string") {
    return value.toUpperCase();
  } else if (typeof value === "number") {
    return value * 2;
  } else {
    return value ? "Yes" : "No";
  }
}

console.log(processValue("hello")); // "HELLO"
console.log(processValue(5)); // 10
console.log(processValue(true)); // "Yes"

// Overloads for different parameter combinations
function createElement(tag: string): HTMLElement;
function createElement(tag: string, text: string): HTMLElement;
function createElement(tag: string, text?: string): HTMLElement {
  const element = document.createElement(tag);
  if (text) {
    element.textContent = text;
  }
  return element;
}
```

## 🔄 Generic Functions

Generic functions work with different types while maintaining type safety.

```typescript
// Generic function
function identity<T>(arg: T): T {
  return arg;
}

function getFirstItem<T>(items: T[]): T | undefined {
  return items[0];
}

function createPair<T, U>(first: T, second: U): [T, U] {
  return [first, second];
}

// Using generic functions
const stringResult = identity("hello"); // Type: string
const numberResult = identity(42); // Type: number
const firstString = getFirstItem(["a", "b", "c"]); // Type: string | undefined
const pair = createPair("hello", 42); // Type: [string, number]
```

## 🎪 Callback and Event Handler Typing

```typescript
// Typing event handlers
type ClickHandler = (event: MouseEvent) => void;
type KeyHandler = (event: KeyboardEvent) => void;

function addClickListener(element: HTMLElement, handler: ClickHandler): void {
  element.addEventListener("click", handler);
}

function addKeyListener(element: HTMLElement, handler: KeyHandler): void {
  element.addEventListener("keydown", handler);
}

// Typing async callbacks
type AsyncCallback<T> = (data: T) => Promise<void>;

async function fetchData<T>(
  url: string,
  callback: AsyncCallback<T>
): Promise<void> {
  try {
    const response = await fetch(url);
    const data = await response.json();
    await callback(data);
  } catch (error) {
    console.error("Error fetching data:", error);
  }
}
```

## 💻 Task: Typed Calculator Functions

Type your calculator functions with TypeScript and create a comprehensive calculator system.

### Step 1: Understanding the Task

We want to:

1. Create typed calculator functions with proper parameter and return types
2. Build a calculator class with typed methods
3. Add error handling with typed exceptions
4. Create a function type system for operations

### Step 2: Create the Calculator Types

Create `src/calculator-types.ts`:

```typescript
// src/calculator-types.ts

// Basic operation types
export type Operation =
  | "add"
  | "subtract"
  | "multiply"
  | "divide"
  | "power"
  | "sqrt";

// Function type for basic operations
export type BasicOperation = (a: number, b: number) => number;

// Function type for single-parameter operations
export type SingleOperation = (a: number) => number;

// Function type for all operations
export type CalculatorOperation = BasicOperation | SingleOperation;

// Calculator result type
export interface CalculatorResult {
  result: number;
  operation: string;
  operands: number[];
  timestamp: Date;
}

// Calculator error type
export interface CalculatorError {
  message: string;
  operation: string;
  operands: number[];
  timestamp: Date;
}

// Calculator history entry
export interface HistoryEntry {
  id: number;
  result: CalculatorResult;
  success: boolean;
}

// Calculator configuration
export interface CalculatorConfig {
  precision: number;
  maxHistory: number;
  allowNegativeResults: boolean;
  enableLogging: boolean;
}
```

### Step 3: Create the Calculator Class

Create `src/calculator.ts`:

```typescript
// src/calculator.ts
import {
  Operation,
  BasicOperation,
  SingleOperation,
  CalculatorResult,
  CalculatorError,
  HistoryEntry,
  CalculatorConfig,
} from "./calculator-types";

export class Calculator {
  private history: HistoryEntry[] = [];
  private config: CalculatorConfig;
  private operationId: number = 0;

  constructor(config: Partial<CalculatorConfig> = {}) {
    this.config = {
      precision: 2,
      maxHistory: 100,
      allowNegativeResults: true,
      enableLogging: false,
      ...config,
    };
  }

  // Basic arithmetic operations
  private add: BasicOperation = (a: number, b: number): number => {
    return this.round(a + b);
  };

  private subtract: BasicOperation = (a: number, b: number): number => {
    const result = a - b;
    if (!this.config.allowNegativeResults && result < 0) {
      throw new Error("Negative results are not allowed");
    }
    return this.round(result);
  };

  private multiply: BasicOperation = (a: number, b: number): number => {
    return this.round(a * b);
  };

  private divide: BasicOperation = (a: number, b: number): number => {
    if (b === 0) {
      throw new Error("Division by zero is not allowed");
    }
    return this.round(a / b);
  };

  private power: BasicOperation = (a: number, b: number): number => {
    return this.round(Math.pow(a, b));
  };

  private sqrt: SingleOperation = (a: number): number => {
    if (a < 0) {
      throw new Error("Square root of negative number is not allowed");
    }
    return this.round(Math.sqrt(a));
  };

  // Public method to perform operations
  public calculate(
    operation: Operation,
    ...operands: number[]
  ): CalculatorResult {
    try {
      let result: number;
      let operationString: string;

      switch (operation) {
        case "add":
          if (operands.length !== 2)
            throw new Error("Add operation requires exactly 2 operands");
          result = this.add(operands[0], operands[1]);
          operationString = `${operands[0]} + ${operands[1]}`;
          break;

        case "subtract":
          if (operands.length !== 2)
            throw new Error("Subtract operation requires exactly 2 operands");
          result = this.subtract(operands[0], operands[1]);
          operationString = `${operands[0]} - ${operands[1]}`;
          break;

        case "multiply":
          if (operands.length !== 2)
            throw new Error("Multiply operation requires exactly 2 operands");
          result = this.multiply(operands[0], operands[1]);
          operationString = `${operands[0]} × ${operands[1]}`;
          break;

        case "divide":
          if (operands.length !== 2)
            throw new Error("Divide operation requires exactly 2 operands");
          result = this.divide(operands[0], operands[1]);
          operationString = `${operands[0]} ÷ ${operands[1]}`;
          break;

        case "power":
          if (operands.length !== 2)
            throw new Error("Power operation requires exactly 2 operands");
          result = this.power(operands[0], operands[1]);
          operationString = `${operands[0]}^${operands[1]}`;
          break;

        case "sqrt":
          if (operands.length !== 1)
            throw new Error("Square root operation requires exactly 1 operand");
          result = this.sqrt(operands[0]);
          operationString = `√${operands[0]}`;
          break;

        default:
          throw new Error(`Unknown operation: ${operation}`);
      }

      const calculatorResult: CalculatorResult = {
        result,
        operation: operationString,
        operands: [...operands],
        timestamp: new Date(),
      };

      this.addToHistory(calculatorResult, true);
      this.log(`Calculation successful: ${operationString} = ${result}`);

      return calculatorResult;
    } catch (error) {
      const calculatorError: CalculatorError = {
        message: error instanceof Error ? error.message : "Unknown error",
        operation: operation,
        operands: [...operands],
        timestamp: new Date(),
      };

      this.addToHistory(calculatorError, false);
      this.log(`Calculation failed: ${calculatorError.message}`);

      throw error;
    }
  }

  // Chain operations
  public chain(initialValue: number): CalculatorChain {
    return new CalculatorChain(this, initialValue);
  }

  // Get calculation history
  public getHistory(): HistoryEntry[] {
    return [...this.history];
  }

  // Clear history
  public clearHistory(): void {
    this.history = [];
    this.operationId = 0;
    this.log("History cleared");
  }

  // Get configuration
  public getConfig(): CalculatorConfig {
    return { ...this.config };
  }

  // Update configuration
  public updateConfig(newConfig: Partial<CalculatorConfig>): void {
    this.config = { ...this.config, ...newConfig };
    this.log("Configuration updated");
  }

  // Private helper methods
  private round(value: number): number {
    return (
      Math.round(value * Math.pow(10, this.config.precision)) /
      Math.pow(10, this.config.precision)
    );
  }

  private addToHistory(
    result: CalculatorResult | CalculatorError,
    success: boolean
  ): void {
    const entry: HistoryEntry = {
      id: ++this.operationId,
      result: result as CalculatorResult,
      success,
    };

    this.history.push(entry);

    // Limit history size
    if (this.history.length > this.config.maxHistory) {
      this.history.shift();
    }
  }

  private log(message: string): void {
    if (this.config.enableLogging) {
      console.log(`[Calculator] ${new Date().toISOString()}: ${message}`);
    }
  }
}

// Calculator chain class for fluent operations
export class CalculatorChain {
  private calculator: Calculator;
  private currentValue: number;

  constructor(calculator: Calculator, initialValue: number) {
    this.calculator = calculator;
    this.currentValue = initialValue;
  }

  public add(value: number): CalculatorChain {
    const result = this.calculator.calculate("add", this.currentValue, value);
    this.currentValue = result.result;
    return this;
  }

  public subtract(value: number): CalculatorChain {
    const result = this.calculator.calculate(
      "subtract",
      this.currentValue,
      value
    );
    this.currentValue = result.result;
    return this;
  }

  public multiply(value: number): CalculatorChain {
    const result = this.calculator.calculate(
      "multiply",
      this.currentValue,
      value
    );
    this.currentValue = result.result;
    return this;
  }

  public divide(value: number): CalculatorChain {
    const result = this.calculator.calculate(
      "divide",
      this.currentValue,
      value
    );
    this.currentValue = result.result;
    return this;
  }

  public power(value: number): CalculatorChain {
    const result = this.calculator.calculate("power", this.currentValue, value);
    this.currentValue = result.result;
    return this;
  }

  public sqrt(): CalculatorChain {
    const result = this.calculator.calculate("sqrt", this.currentValue);
    this.currentValue = result.result;
    return this;
  }

  public getValue(): number {
    return this.currentValue;
  }

  public result(): number {
    return this.currentValue;
  }
}
```

### Step 4: Create the Main Application

Create `src/index.ts`:

```typescript
// src/index.ts
import { Calculator } from "./calculator";

// Create calculator instance with logging enabled
const calculator = new Calculator({
  precision: 4,
  maxHistory: 50,
  allowNegativeResults: true,
  enableLogging: true,
});

console.log("=== Typed Calculator Demo ===\n");

// Test basic operations
console.log("=== Basic Operations ===");
try {
  const addResult = calculator.calculate("add", 10, 5);
  console.log(`${addResult.operation} = ${addResult.result}`);

  const subtractResult = calculator.calculate("subtract", 10, 3);
  console.log(`${subtractResult.operation} = ${subtractResult.result}`);

  const multiplyResult = calculator.calculate("multiply", 4, 7);
  console.log(`${multiplyResult.operation} = ${multiplyResult.result}`);

  const divideResult = calculator.calculate("divide", 20, 4);
  console.log(`${divideResult.operation} = ${divideResult.result}`);

  const powerResult = calculator.calculate("power", 2, 3);
  console.log(`${powerResult.operation} = ${powerResult.result}`);

  const sqrtResult = calculator.calculate("sqrt", 16);
  console.log(`${sqrtResult.operation} = ${sqrtResult.result}`);
} catch (error) {
  console.error("Calculation error:", error);
}

// Test error handling
console.log("\n=== Error Handling ===");
try {
  calculator.calculate("divide", 10, 0);
} catch (error) {
  console.log("Caught expected error:", error);
}

try {
  calculator.calculate("sqrt", -4);
} catch (error) {
  console.log("Caught expected error:", error);
}

// Test chaining
console.log("\n=== Chaining Operations ===");
const chainResult = calculator
  .chain(10)
  .add(5)
  .multiply(2)
  .subtract(3)
  .divide(4)
  .result();

console.log("Chain result:", chainResult);

// Test configuration
console.log("\n=== Configuration ===");
console.log("Current config:", calculator.getConfig());

calculator.updateConfig({ precision: 6 });
console.log("Updated precision to 6");

const preciseResult = calculator.calculate("divide", 1, 3);
console.log(`1 ÷ 3 = ${preciseResult.result}`);

// Test history
console.log("\n=== Calculation History ===");
const history = calculator.getHistory();
console.log(`Total calculations: ${history.length}`);
console.log("Recent calculations:");
history.slice(-5).forEach((entry) => {
  const status = entry.success ? "✓" : "✗";
  console.log(`${status} ${entry.result.operation} = ${entry.result.result}`);
});

// Demonstrate type safety
console.log("\n=== Type Safety Demo ===");

// Function type examples
type MathFunction = (a: number, b: number) => number;

const typedAdd: MathFunction = (a, b) => a + b;
const typedMultiply: MathFunction = (a, b) => a * b;

console.log("Typed add:", typedAdd(5, 3));
console.log("Typed multiply:", typedMultiply(4, 7));

// Callback function typing
type CalculationCallback = (result: number, operation: string) => void;

function performCalculation(
  a: number,
  b: number,
  operation: MathFunction,
  callback: CalculationCallback
): void {
  const result = operation(a, b);
  callback(result, "custom operation");
}

performCalculation(10, 5, typedAdd, (result, operation) => {
  console.log(`Callback result: ${operation} = ${result}`);
});

// Generic function example
function createOperation<T extends number>(
  operation: (a: T, b: T) => T
): (a: T, b: T) => T {
  return operation;
}

const numberAdd = createOperation((a: number, b: number) => a + b);
console.log("Generic operation:", numberAdd(15, 25));
```

### Step 5: Test Your Application

```bash
# Compile and run
npm run build
npm start

# Or run directly
npm run dev
```

### Step 6: Expected Output

```
=== Typed Calculator Demo ===

=== Basic Operations ===
10 + 5 = 15
10 - 3 = 7
4 × 7 = 28
20 ÷ 4 = 5
2^3 = 8
√16 = 4

=== Error Handling ===
Caught expected error: Error: Division by zero is not allowed
Caught expected error: Error: Square root of negative number is not allowed

=== Chaining Operations ===
Chain result: 5.5

=== Configuration ===
Current config: { precision: 4, maxHistory: 50, allowNegativeResults: true, enableLogging: true }
Updated precision to 6
1 ÷ 3 = 0.333333

=== Calculation History ===
Total calculations: 8
Recent calculations:
✓ 10 + 5 = 15
✓ 10 - 3 = 7
✓ 4 × 7 = 28
✓ 20 ÷ 4 = 5
✓ 2^3 = 8
✓ √16 = 4

=== Type Safety Demo ===
Typed add: 8
Typed multiply: 28
Callback result: custom operation = 15
Generic operation: 40
```

### Step 7: Bonus Challenges

1. Add more mathematical operations (trigonometry, logarithms)
2. Create a calculator with memory functions
3. Add unit conversion functions
4. Create a calculator with different number bases
5. Add a calculator with scientific notation support
6. Create a calculator with expression parsing

## 🧠 Reflection

What happens if you return the wrong type?

**Think about:**

- How does TypeScript help catch function type errors?
- What are the benefits of typing function parameters and return values?
- How do function overloads improve code usability?
- When would you use generic functions?

**Write your answer here:**

```
[Your reflection goes here - just a few sentences about what you learned]
```

## 📖 Additional Reading

- [TypeScript Functions](https://www.typescriptlang.org/docs/handbook/2/functions.html)
- [TypeScript Function Overloads](https://www.typescriptlang.org/docs/handbook/2/functions.html#function-overloads)
- [TypeScript Generics](https://www.typescriptlang.org/docs/handbook/2/generics.html)

## ✅ Success Criteria

- [ ] I can type function parameters and return values
- [ ] I understand how to create function type definitions
- [ ] I can use optional and default parameters
- [ ] I understand how function overloads work
- [ ] I can type arrow functions and callbacks
- [ ] I understand generic functions
- [ ] I successfully created typed calculator functions
- [ ] I can debug function typing errors
- [ ] I understand how function typing improves code quality

## 🎉 Congratulations!

You've learned how to type functions in TypeScript! Function typing makes your code more reliable and self-documenting. Tomorrow we'll learn about generics and unions - advanced TypeScript features that make your code more flexible and reusable!
