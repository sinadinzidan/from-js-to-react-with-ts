# Day 15 — Generics & Unions

## 🎯 What You'll Learn Today

- What generics are and how to use them
- How to create reusable and flexible type-safe code
- What union types are and when to use them
- How to combine generics with other TypeScript features
- How to create type-safe utility functions

## 📚 The Big Picture

Yesterday you learned about function typing. Today you'll learn about generics and unions - powerful TypeScript features that make your code more flexible and reusable. Think of generics like templates: they let you write code that works with different types while maintaining type safety.

## 🔍 Step-by-Step Learning

### What Are Generics?

Generics allow you to write code that works with different types while maintaining type safety. They're like placeholders for types that get filled in when you use the code.

**Real-world analogy:** A recipe template

- A basic recipe template works for different ingredients
- You can make chocolate cake or vanilla cake using the same template
- Generics work the same way for different data types

## 🔧 Basic Generics

### Simple Generic Functions

```typescript
// Generic function that works with any type
function identity<T>(arg: T): T {
  return arg;
}

// Using the generic function
const stringResult = identity<string>("hello"); // Type: string
const numberResult = identity<number>(42); // Type: number
const booleanResult = identity<boolean>(true); // Type: boolean

// TypeScript can often infer the type
const inferredString = identity("hello"); // Type: string (inferred)
const inferredNumber = identity(42); // Type: number (inferred)
```

### Generic Arrays

```typescript
// Generic function for arrays
function getFirstItem<T>(items: T[]): T | undefined {
  return items[0];
}

function getLastItem<T>(items: T[]): T | undefined {
  return items[items.length - 1];
}

function filterItems<T>(items: T[], predicate: (item: T) => boolean): T[] {
  return items.filter(predicate);
}

// Using generic array functions
const numbers = [1, 2, 3, 4, 5];
const strings = ["hello", "world", "typescript"];

const firstNumber = getFirstItem(numbers); // Type: number | undefined
const lastString = getLastItem(strings); // Type: string | undefined
const evenNumbers = filterItems(numbers, (n) => n % 2 === 0); // Type: number[]
```

### Multiple Generic Parameters

```typescript
// Function with multiple generic parameters
function createPair<T, U>(first: T, second: U): [T, U] {
  return [first, second];
}

function combineArrays<T, U>(arr1: T[], arr2: U[]): (T | U)[] {
  return [...arr1, ...arr2];
}

// Using multiple generics
const pair = createPair("hello", 42); // Type: [string, number]
const mixedArray = combineArrays([1, 2, 3], ["a", "b", "c"]); // Type: (string | number)[]
```

## 🏗️ Generic Classes

### Basic Generic Class

```typescript
// Generic class for a simple container
class Container<T> {
  private items: T[] = [];

  add(item: T): void {
    this.items.push(item);
  }

  get(index: number): T | undefined {
    return this.items[index];
  }

  getAll(): T[] {
    return [...this.items];
  }

  remove(index: number): T | undefined {
    return this.items.splice(index, 1)[0];
  }

  size(): number {
    return this.items.length;
  }
}

// Using the generic class
const stringContainer = new Container<string>();
stringContainer.add("hello");
stringContainer.add("world");
console.log(stringContainer.getAll()); // ["hello", "world"]

const numberContainer = new Container<number>();
numberContainer.add(1);
numberContainer.add(2);
numberContainer.add(3);
console.log(numberContainer.getAll()); // [1, 2, 3]
```

### Generic Class with Constraints

```typescript
// Generic class with constraints
interface Comparable {
  compareTo(other: Comparable): number;
}

class SortedContainer<T extends Comparable> {
  private items: T[] = [];

  add(item: T): void {
    this.items.push(item);
    this.items.sort((a, b) => a.compareTo(b));
  }

  getAll(): T[] {
    return [...this.items];
  }
}

// Example class that implements Comparable
class Person implements Comparable {
  constructor(public name: string, public age: number) {}

  compareTo(other: Person): number {
    return this.age - other.age;
  }
}

// Using the constrained generic class
const personContainer = new SortedContainer<Person>();
personContainer.add(new Person("Alice", 25));
personContainer.add(new Person("Bob", 30));
personContainer.add(new Person("Charlie", 20));
console.log(personContainer.getAll()); // Sorted by age
```

## 🔗 Union Types

Union types allow a variable to be one of several types.

### Basic Union Types

```typescript
// Union of primitive types
type StringOrNumber = string | number;
type Status = "loading" | "success" | "error";

// Using union types
let value: StringOrNumber = "hello";
value = 42; // Also valid

let currentStatus: Status = "loading";
currentStatus = "success"; // Valid
// currentStatus = "pending"; // Error: not in the union

// Union with arrays
type StringOrNumberArray = (string | number)[];
const mixedArray: StringOrNumberArray = ["hello", 42, "world", 100];
```

### Union Types with Functions

```typescript
// Function that accepts union types
function processValue(value: string | number): string {
  if (typeof value === "string") {
    return value.toUpperCase();
  } else {
    return value.toString();
  }
}

// Function that returns union types
function parseInput(input: string): string | number | boolean {
  if (input === "true") return true;
  if (input === "false") return false;
  if (!isNaN(Number(input))) return Number(input);
  return input;
}

console.log(processValue("hello")); // "HELLO"
console.log(processValue(42)); // "42"
console.log(parseInput("123")); // 123
console.log(parseInput("true")); // true
```

## 🎯 Advanced Generic Patterns

### Generic Constraints

```typescript
// Generic with length constraint
interface Lengthwise {
  length: number;
}

function logLength<T extends Lengthwise>(arg: T): T {
  console.log(arg.length);
  return arg;
}

// Using the constrained generic
logLength("hello"); // 5
logLength([1, 2, 3]); // 3
logLength({ length: 10, value: "test" }); // 10
```

### Generic Utility Types

```typescript
// Generic utility function
function createApiResponse<T>(
  data: T,
  success: boolean = true
): {
  data: T;
  success: boolean;
  timestamp: Date;
} {
  return {
    data,
    success,
    timestamp: new Date(),
  };
}

// Using the utility function
const userResponse = createApiResponse({ name: "Alice", age: 25 });
const errorResponse = createApiResponse("User not found", false);

console.log(userResponse.data.name); // "Alice"
console.log(errorResponse.data); // "User not found"
```

### Generic with Default Types

```typescript
// Generic with default type
interface ApiResponse<T = any> {
  data: T;
  success: boolean;
  message?: string;
}

// Using with default type
const response1: ApiResponse = { data: "hello", success: true };

// Using with specific type
const response2: ApiResponse<User> = {
  data: { name: "Alice", age: 25 },
  success: true,
};
```

## 💻 Task: Generic Utility Functions

Create a generic function that merges two objects and build a comprehensive utility library.

### Step 1: Understanding the Task

We want to:

1. Create generic utility functions that work with different types
2. Build a type-safe object merging system
3. Create reusable generic functions for common operations
4. Demonstrate the power of generics and unions

### Step 2: Create the Utility Types

Create `src/utility-types.ts`:

```typescript
// src/utility-types.ts

// Basic utility types
export type Optional<T> = T | undefined;
export type Nullable<T> = T | null;
export type Maybe<T> = T | null | undefined;

// Object utility types
export type Partial<T> = {
  [P in keyof T]?: T[P];
};

export type Required<T> = {
  [P in keyof T]-?: T[P];
};

export type Readonly<T> = {
  readonly [P in keyof T]: T[P];
};

// Function utility types
export type FunctionType<T extends any[], R> = (...args: T) => R;
export type AsyncFunctionType<T extends any[], R> = (...args: T) => Promise<R>;

// Array utility types
export type NonEmptyArray<T> = [T, ...T[]];
export type ArrayElement<T> = T extends (infer U)[] ? U : never;

// Object merging types
export type DeepPartial<T> = {
  [P in keyof T]?: T[P] extends object ? DeepPartial<T[P]> : T[P];
};

export type Merge<T, U> = {
  [K in keyof T | keyof U]: K extends keyof U
    ? U[K]
    : K extends keyof T
    ? T[K]
    : never;
};

// Validation types
export type ValidationResult<T> =
  | {
      success: true;
      data: T;
    }
  | {
      success: false;
      error: string;
    };

// API response types
export type ApiResponse<T = any> = {
  data: T;
  success: boolean;
  message?: string;
  timestamp: Date;
};

export type ApiError = {
  error: string;
  code: number;
  details?: any;
  timestamp: Date;
};
```

### Step 3: Create the Utility Functions

Create `src/utilities.ts`:

```typescript
// src/utilities.ts
import {
  Optional,
  Nullable,
  Maybe,
  ValidationResult,
  ApiResponse,
  ApiError,
  Merge,
  DeepPartial,
} from "./utility-types";

// Generic object utilities
export class ObjectUtils {
  // Deep merge two objects
  static merge<T extends object, U extends object>(
    target: T,
    source: U
  ): Merge<T, U> {
    const result = { ...target } as any;

    for (const key in source) {
      if (source.hasOwnProperty(key)) {
        const sourceValue = source[key];
        const targetValue = result[key];

        if (this.isObject(sourceValue) && this.isObject(targetValue)) {
          result[key] = this.merge(targetValue, sourceValue);
        } else {
          result[key] = sourceValue;
        }
      }
    }

    return result as Merge<T, U>;
  }

  // Shallow merge multiple objects
  static mergeAll<T extends object>(...objects: T[]): T {
    return Object.assign({}, ...objects);
  }

  // Pick specific properties from an object
  static pick<T extends object, K extends keyof T>(
    obj: T,
    keys: K[]
  ): Pick<T, K> {
    const result = {} as Pick<T, K>;
    keys.forEach((key) => {
      if (key in obj) {
        result[key] = obj[key];
      }
    });
    return result;
  }

  // Omit specific properties from an object
  static omit<T extends object, K extends keyof T>(
    obj: T,
    keys: K[]
  ): Omit<T, K> {
    const result = { ...obj };
    keys.forEach((key) => {
      delete result[key];
    });
    return result;
  }

  // Check if value is an object
  private static isObject(value: any): value is object {
    return value !== null && typeof value === "object" && !Array.isArray(value);
  }
}

// Generic array utilities
export class ArrayUtils {
  // Remove duplicates from array
  static unique<T>(array: T[]): T[] {
    return [...new Set(array)];
  }

  // Group array items by key
  static groupBy<T, K extends keyof T>(
    array: T[],
    key: K
  ): Record<string, T[]> {
    return array.reduce((groups, item) => {
      const groupKey = String(item[key]);
      if (!groups[groupKey]) {
        groups[groupKey] = [];
      }
      groups[groupKey].push(item);
      return groups;
    }, {} as Record<string, T[]>);
  }

  // Chunk array into smaller arrays
  static chunk<T>(array: T[], size: number): T[][] {
    const chunks: T[][] = [];
    for (let i = 0; i < array.length; i += size) {
      chunks.push(array.slice(i, i + size));
    }
    return chunks;
  }

  // Flatten nested arrays
  static flatten<T>(array: (T | T[])[]): T[] {
    return array.reduce((flat, item) => {
      return flat.concat(Array.isArray(item) ? this.flatten(item) : item);
    }, [] as T[]);
  }
}

// Generic validation utilities
export class ValidationUtils {
  // Validate email
  static validateEmail(email: string): ValidationResult<string> {
    const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
    if (emailRegex.test(email)) {
      return { success: true, data: email };
    } else {
      return { success: false, error: "Invalid email format" };
    }
  }

  // Validate number range
  static validateNumberRange(
    value: number,
    min: number,
    max: number
  ): ValidationResult<number> {
    if (value >= min && value <= max) {
      return { success: true, data: value };
    } else {
      return {
        success: false,
        error: `Value must be between ${min} and ${max}`,
      };
    }
  }

  // Validate required fields
  static validateRequired<T extends object>(
    obj: T,
    requiredFields: (keyof T)[]
  ): ValidationResult<T> {
    const missingFields = requiredFields.filter((field) => {
      const value = obj[field];
      return value === undefined || value === null || value === "";
    });

    if (missingFields.length === 0) {
      return { success: true, data: obj };
    } else {
      return {
        success: false,
        error: `Missing required fields: ${missingFields.join(", ")}`,
      };
    }
  }
}

// Generic API utilities
export class ApiUtils {
  // Create success response
  static createSuccessResponse<T>(data: T, message?: string): ApiResponse<T> {
    return {
      data,
      success: true,
      message,
      timestamp: new Date(),
    };
  }

  // Create error response
  static createErrorResponse(
    error: string,
    code: number = 400,
    details?: any
  ): ApiError {
    return {
      error,
      code,
      details,
      timestamp: new Date(),
    };
  }

  // Simulate API call with generic response
  static async simulateApiCall<T>(
    data: T,
    shouldSucceed: boolean = true,
    delay: number = 1000
  ): Promise<ApiResponse<T> | ApiError> {
    return new Promise((resolve) => {
      setTimeout(() => {
        if (shouldSucceed) {
          resolve(this.createSuccessResponse(data));
        } else {
          resolve(this.createErrorResponse("Simulated API error"));
        }
      }, delay);
    });
  }
}

// Generic function utilities
export class FunctionUtils {
  // Debounce function
  static debounce<T extends (...args: any[]) => any>(
    func: T,
    delay: number
  ): (...args: Parameters<T>) => void {
    let timeoutId: NodeJS.Timeout;
    return (...args: Parameters<T>) => {
      clearTimeout(timeoutId);
      timeoutId = setTimeout(() => func(...args), delay);
    };
  }

  // Throttle function
  static throttle<T extends (...args: any[]) => any>(
    func: T,
    delay: number
  ): (...args: Parameters<T>) => void {
    let lastCall = 0;
    return (...args: Parameters<T>) => {
      const now = Date.now();
      if (now - lastCall >= delay) {
        lastCall = now;
        func(...args);
      }
    };
  }

  // Memoize function
  static memoize<T extends (...args: any[]) => any>(func: T): T {
    const cache = new Map();
    return ((...args: Parameters<T>) => {
      const key = JSON.stringify(args);
      if (cache.has(key)) {
        return cache.get(key);
      }
      const result = func(...args);
      cache.set(key, result);
      return result;
    }) as T;
  }
}
```

### Step 4: Create the Main Application

Create `src/index.ts`:

```typescript
// src/index.ts
import {
  ObjectUtils,
  ArrayUtils,
  ValidationUtils,
  ApiUtils,
  FunctionUtils,
} from "./utilities";

console.log("=== Generic Utilities Demo ===\n");

// Object utilities demo
console.log("=== Object Utilities ===");

const user1 = {
  name: "Alice",
  age: 25,
  email: "alice@example.com",
  preferences: {
    theme: "dark",
    notifications: true,
  },
};

const user2 = {
  age: 26,
  city: "New York",
  preferences: {
    theme: "light",
    language: "en",
  },
};

// Merge objects
const mergedUser = ObjectUtils.merge(user1, user2);
console.log("Merged user:", mergedUser);

// Pick specific properties
const userSummary = ObjectUtils.pick(user1, ["name", "age"]);
console.log("User summary:", userSummary);

// Omit specific properties
const userWithoutEmail = ObjectUtils.omit(user1, ["email"]);
console.log("User without email:", userWithoutEmail);

// Array utilities demo
console.log("\n=== Array Utilities ===");

const numbers = [1, 2, 2, 3, 3, 4, 5, 5];
const uniqueNumbers = ArrayUtils.unique(numbers);
console.log("Unique numbers:", uniqueNumbers);

const users = [
  { name: "Alice", role: "admin", age: 25 },
  { name: "Bob", role: "user", age: 30 },
  { name: "Charlie", role: "admin", age: 35 },
  { name: "Diana", role: "user", age: 28 },
];

const groupedByRole = ArrayUtils.groupBy(users, "role");
console.log("Grouped by role:", groupedByRole);

const chunkedUsers = ArrayUtils.chunk(users, 2);
console.log("Chunked users:", chunkedUsers);

const nestedArray = [1, [2, 3], [4, [5, 6]], 7];
const flattenedArray = ArrayUtils.flatten(nestedArray);
console.log("Flattened array:", flattenedArray);

// Validation utilities demo
console.log("\n=== Validation Utilities ===");

const emailResult = ValidationUtils.validateEmail("alice@example.com");
console.log("Email validation:", emailResult);

const numberResult = ValidationUtils.validateNumberRange(15, 10, 20);
console.log("Number validation:", numberResult);

const requiredFieldsResult = ValidationUtils.validateRequired(
  { name: "Alice", age: 25, email: "alice@example.com" },
  ["name", "age", "email"]
);
console.log("Required fields validation:", requiredFieldsResult);

// API utilities demo
console.log("\n=== API Utilities ===");

const successResponse = ApiUtils.createSuccessResponse(
  { message: "Operation successful" },
  "Data retrieved successfully"
);
console.log("Success response:", successResponse);

const errorResponse = ApiUtils.createErrorResponse("User not found", 404, {
  userId: 123,
});
console.log("Error response:", errorResponse);

// Function utilities demo
console.log("\n=== Function Utilities ===");

// Debounced function
const debouncedLog = FunctionUtils.debounce((message: string) => {
  console.log("Debounced:", message);
}, 1000);

// Throttled function
const throttledLog = FunctionUtils.throttle((message: string) => {
  console.log("Throttled:", message);
}, 1000);

// Memoized function
const expensiveCalculation = FunctionUtils.memoize((n: number): number => {
  console.log(`Calculating for ${n}...`);
  return n * n * n;
});

console.log("Memoized calculation (first call):", expensiveCalculation(5));
console.log("Memoized calculation (second call):", expensiveCalculation(5));
console.log("Memoized calculation (third call):", expensiveCalculation(5));

// Generic function examples
console.log("\n=== Generic Function Examples ===");

// Generic identity function
function identity<T>(arg: T): T {
  return arg;
}

console.log("Identity string:", identity("hello"));
console.log("Identity number:", identity(42));
console.log("Identity object:", identity({ name: "Alice" }));

// Generic array function
function getFirstAndLast<T>(array: T[]): [T | undefined, T | undefined] {
  return [array[0], array[array.length - 1]];
}

const stringArray = ["a", "b", "c", "d"];
const numberArray = [1, 2, 3, 4, 5];

console.log("First and last strings:", getFirstAndLast(stringArray));
console.log("First and last numbers:", getFirstAndLast(numberArray));

// Generic with constraints
interface Lengthwise {
  length: number;
}

function logLength<T extends Lengthwise>(arg: T): T {
  console.log(`Length: ${arg.length}`);
  return arg;
}

console.log("String length:", logLength("hello"));
console.log("Array length:", logLength([1, 2, 3, 4, 5]));

// Union type examples
console.log("\n=== Union Type Examples ===");

type StringOrNumber = string | number;
type Status = "loading" | "success" | "error";

function processValue(value: StringOrNumber): string {
  if (typeof value === "string") {
    return value.toUpperCase();
  } else {
    return value.toString();
  }
}

function handleStatus(status: Status): string {
  switch (status) {
    case "loading":
      return "Please wait...";
    case "success":
      return "Operation completed successfully!";
    case "error":
      return "An error occurred.";
    default:
      return "Unknown status";
  }
}

console.log("Process string:", processValue("hello"));
console.log("Process number:", processValue(42));
console.log("Handle loading:", handleStatus("loading"));
console.log("Handle success:", handleStatus("success"));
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
=== Generic Utilities Demo ===

=== Object Utilities ===
Merged user: {
  name: 'Alice',
  age: 26,
  email: 'alice@example.com',
  city: 'New York',
  preferences: { theme: 'light', notifications: true, language: 'en' }
}
User summary: { name: 'Alice', age: 25 }
User without email: { name: 'Alice', age: 25, preferences: { ... } }

=== Array Utilities ===
Unique numbers: [ 1, 2, 3, 4, 5 ]
Grouped by role: {
  admin: [ { name: 'Alice', role: 'admin', age: 25 }, { name: 'Charlie', role: 'admin', age: 35 } ],
  user: [ { name: 'Bob', role: 'user', age: 30 }, { name: 'Diana', role: 'user', age: 28 } ]
}
Chunked users: [
  [ { name: 'Alice', role: 'admin', age: 25 }, { name: 'Bob', role: 'user', age: 30 } ],
  [ { name: 'Charlie', role: 'admin', age: 35 }, { name: 'Diana', role: 'user', age: 28 } ]
]
Flattened array: [ 1, 2, 3, 4, 5, 6, 7 ]

=== Validation Utilities ===
Email validation: { success: true, data: 'alice@example.com' }
Number validation: { success: true, data: 15 }
Required fields validation: { success: true, data: { name: 'Alice', age: 25, email: 'alice@example.com' } }

=== API Utilities ===
Success response: {
  data: { message: 'Operation successful' },
  success: true,
  message: 'Data retrieved successfully',
  timestamp: 2024-01-20T10:30:00.000Z
}
Error response: {
  error: 'User not found',
  code: 404,
  details: { userId: 123 },
  timestamp: 2024-01-20T10:30:00.000Z
}

=== Function Utilities ===
Calculating for 5...
Memoized calculation (first call): 125
Memoized calculation (second call): 125
Memoized calculation (third call): 125

=== Generic Function Examples ===
Identity string: hello
Identity number: 42
Identity object: { name: 'Alice' }
First and last strings: [ 'a', 'd' ]
First and last numbers: [ 1, 5 ]
Length: 5
Length: 5
String length: hello
Array length: [ 1, 2, 3, 4, 5 ]

=== Union Type Examples ===
Process string: HELLO
Process number: 42
Handle loading: Please wait...
Handle success: Operation completed successfully!
```

### Step 7: Bonus Challenges

1. Add more generic utility functions
2. Create a generic cache system
3. Add generic sorting and filtering functions
4. Create a generic event system
5. Add generic serialization/deserialization
6. Create a generic state management system

## 🧠 Reflection

When would you use a union type vs. a generic?

**Think about:**

- What are the benefits of using generics in your code?
- How do generics help with code reusability?
- When would you choose union types over generics?
- How do generics and unions work together?

**Write your answer here:**

```
[Your reflection goes here - just a few sentences about what you learned]
```

## 📖 Additional Reading

- [TypeScript Generics](https://www.typescriptlang.org/docs/handbook/2/generics.html)
- [TypeScript Union Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#union-types)
- [TypeScript Utility Types](https://www.typescriptlang.org/docs/handbook/utility-types.html)

## ✅ Success Criteria

- [ ] I understand what generics are and how to use them
- [ ] I can create reusable and flexible type-safe code
- [ ] I understand what union types are and when to use them
- [ ] I can combine generics with other TypeScript features
- [ ] I can create type-safe utility functions
- [ ] I understand generic constraints and default types
- [ ] I successfully created a generic utility library
- [ ] I can debug generic and union type errors
- [ ] I understand when to use generics vs unions

## 🎉 Congratulations!

You've completed the TypeScript basics section! You now have a solid understanding of:

- TypeScript setup and configuration
- Basic types and type annotations
- Interfaces and type aliases
- Function typing
- Generics and union types

Tomorrow we'll start learning about advanced TypeScript features - enums, literal types, and working with the DOM in TypeScript!
