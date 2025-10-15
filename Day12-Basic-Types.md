# Day 12 — Basic Types

## 🎯 What You'll Learn Today

- How to specify types for variables in TypeScript
- The difference between basic types: `string`, `number`, `boolean`
- How to use `any` and `unknown` types
- How to work with arrays and tuples
- How to create type annotations for functions

## 📚 The Big Picture

Yesterday you set up TypeScript. Today you'll learn about basic types - the foundation of TypeScript's type system. Think of types like labels on boxes: they tell you what kind of content is inside, so you know how to handle it safely.

## 🔍 Step-by-Step Learning

### What Are Types?

Types in TypeScript are annotations that tell the compiler what kind of data a variable should hold. This helps catch errors before your code runs and makes your code more self-documenting.

**Real-world analogy:** Food labels

- A label saying "Milk" tells you it's a liquid dairy product
- A label saying "Apples" tells you it's fruit
- TypeScript types work the same way for your code

## 📝 Basic Type Annotations

### String Type

```typescript
// Explicit type annotation
let name: string = "Alice";
let message: string = "Hello, TypeScript!";

// TypeScript can also infer types
let greeting = "Hello"; // TypeScript knows this is a string

// String methods work as expected
console.log(name.toUpperCase()); // "ALICE"
console.log(message.length); // 18
```

### Number Type

```typescript
// All numbers are of type 'number' (no separate int/float)
let age: number = 25;
let price: number = 19.99;
let temperature: number = -5;
let infinity: number = Infinity;
let notANumber: number = NaN;

// Math operations work as expected
let sum: number = age + price;
console.log(sum); // 44.99
```

### Boolean Type

```typescript
let isStudent: boolean = true;
let isWorking: boolean = false;
let hasLicense: boolean = true;

// Boolean operations
let canDrive: boolean = isStudent && hasLicense;
console.log(canDrive); // true
```

### Array Types

```typescript
// Array of strings
let fruits: string[] = ["apple", "banana", "orange"];
let colors: Array<string> = ["red", "green", "blue"]; // Alternative syntax

// Array of numbers
let numbers: number[] = [1, 2, 3, 4, 5];
let scores: Array<number> = [95, 87, 92, 78];

// Array of booleans
let flags: boolean[] = [true, false, true];

// Mixed arrays (not recommended, but possible)
let mixed: (string | number)[] = ["hello", 42, "world", 100];
```

### Tuple Types

Tuples are arrays with a fixed number of elements and specific types for each position.

```typescript
// Tuple: [string, number]
let person: [string, number] = ["Alice", 25];

// Tuple: [string, number, boolean]
let user: [string, number, boolean] = ["Bob", 30, true];

// Accessing tuple elements
console.log(person[0]); // "Alice"
console.log(person[1]); // 25

// Tuples are useful for functions that return multiple values
function getUserInfo(): [string, number, boolean] {
  return ["Charlie", 28, false];
}

let [name, age, isActive] = getUserInfo();
console.log(name, age, isActive); // "Charlie", 28, false
```

## 🎭 Special Types

### Any Type

The `any` type disables TypeScript's type checking. Use it sparingly!

```typescript
let anything: any = 42;
anything = "hello";
anything = true;
anything = { name: "Alice" };

// No type checking with 'any'
console.log(anything.someProperty); // No error, but might crash at runtime
```

### Unknown Type

The `unknown` type is safer than `any` - you must check the type before using it.

```typescript
let userInput: unknown = getUserInput();

// This won't work - TypeScript requires type checking
// console.log(userInput.toUpperCase()); // Error!

// Type checking with 'unknown'
if (typeof userInput === "string") {
  console.log(userInput.toUpperCase()); // Now it works!
}

// Type assertion (use carefully)
let userInputAsString = userInput as string;
```

### Void Type

Used for functions that don't return a value.

```typescript
function logMessage(message: string): void {
  console.log(message);
  // No return statement needed
}

function printHello(): void {
  console.log("Hello!");
}
```

### Never Type

Used for functions that never return (throw errors or infinite loops).

```typescript
function throwError(message: string): never {
  throw new Error(message);
}

function infiniteLoop(): never {
  while (true) {
    // This function never returns
  }
}
```

## 🔧 Type Annotations for Functions

### Function Parameters and Return Types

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

// Function that doesn't return anything
function logInfo(info: string): void {
  console.log(info);
}

// Arrow functions with types
const multiply = (a: number, b: number): number => {
  return a * b;
};

const sayGoodbye = (name: string): string => `Goodbye, ${name}!`;
```

### Optional Parameters

```typescript
function createUser(name: string, age?: number): string {
  if (age) {
    return `User: ${name}, Age: ${age}`;
  } else {
    return `User: ${name}`;
  }
}

console.log(createUser("Alice")); // "User: Alice"
console.log(createUser("Bob", 25)); // "User: Bob, Age: 25"
```

### Default Parameters

```typescript
function greetUser(name: string, greeting: string = "Hello"): string {
  return `${greeting}, ${name}!`;
}

console.log(greetUser("Alice")); // "Hello, Alice!"
console.log(greetUser("Bob", "Hi")); // "Hi, Bob!"
```

## 🎯 Type Inference

TypeScript can often figure out types without explicit annotations.

```typescript
// TypeScript infers these types automatically
let name = "Alice"; // string
let age = 25; // number
let isStudent = true; // boolean
let numbers = [1, 2, 3]; // number[]

// You can still add explicit types if you want
let explicitName: string = "Alice";
let explicitAge: number = 25;
```

## 💻 Task: Typed User Profile

Create typed variables for a user profile and demonstrate type safety.

### Step 1: Understanding the Task

We want to:

1. Create a user profile with typed properties
2. Write functions that work with the user data
3. Demonstrate TypeScript's type checking
4. Show how types prevent errors

### Step 2: Create the User Profile

Create `src/user-profile.ts`:

```typescript
// src/user-profile.ts

// Define types for our user profile
type UserRole = "admin" | "user" | "guest";
type UserStatus = "active" | "inactive" | "suspended";

interface UserProfile {
  id: number;
  name: string;
  email: string;
  age: number;
  isVerified: boolean;
  role: UserRole;
  status: UserStatus;
  hobbies: string[];
  scores: number[];
  lastLogin: [number, number, number]; // [year, month, day]
}

// Create a user profile
const user: UserProfile = {
  id: 1,
  name: "Alice Johnson",
  email: "alice@example.com",
  age: 28,
  isVerified: true,
  role: "user",
  status: "active",
  hobbies: ["reading", "swimming", "coding"],
  scores: [95, 87, 92, 78, 96],
  lastLogin: [2024, 1, 15],
};

// Functions that work with the user profile
function getUserDisplayName(user: UserProfile): string {
  return `${user.name} (${user.email})`;
}

function isUserAdmin(user: UserProfile): boolean {
  return user.role === "admin";
}

function canUserAccess(user: UserProfile): boolean {
  return user.status === "active" && user.isVerified;
}

function getAverageScore(user: UserProfile): number {
  if (user.scores.length === 0) {
    return 0;
  }

  const sum = user.scores.reduce((total, score) => total + score, 0);
  return sum / user.scores.length;
}

function addHobby(user: UserProfile, hobby: string): void {
  if (!user.hobbies.includes(hobby)) {
    user.hobbies.push(hobby);
  }
}

function updateLastLogin(
  user: UserProfile,
  year: number,
  month: number,
  day: number
): void {
  user.lastLogin = [year, month, day];
}

function formatLastLogin(user: UserProfile): string {
  const [year, month, day] = user.lastLogin;
  return `${year}-${month.toString().padStart(2, "0")}-${day
    .toString()
    .padStart(2, "0")}`;
}

// Test the functions
console.log("=== User Profile Demo ===");
console.log("Display Name:", getUserDisplayName(user));
console.log("Is Admin:", isUserAdmin(user));
console.log("Can Access:", canUserAccess(user));
console.log("Average Score:", getAverageScore(user));
console.log("Last Login:", formatLastLogin(user));

// Add a new hobby
addHobby(user, "photography");
console.log("Hobbies:", user.hobbies);

// Update last login
updateLastLogin(user, 2024, 1, 20);
console.log("Updated Last Login:", formatLastLogin(user));

// Demonstrate type safety
console.log("\n=== Type Safety Demo ===");

// This will work
const validAge: number = user.age;
console.log("Valid age:", validAge);

// These would cause TypeScript errors (uncomment to see):
// const invalidAge: string = user.age; // Error: Type 'number' is not assignable to type 'string'
// user.role = "superuser"; // Error: Type '"superuser"' is not assignable to type 'UserRole'
// user.scores.push("not a number"); // Error: Argument of type 'string' is not assignable to parameter of type 'number'

// Type checking with unknown
function processUserInput(input: unknown): string {
  if (typeof input === "string") {
    return input.toUpperCase();
  } else if (typeof input === "number") {
    return input.toString();
  } else if (typeof input === "boolean") {
    return input ? "Yes" : "No";
  } else {
    return "Unknown type";
  }
}

console.log("String input:", processUserInput("hello"));
console.log("Number input:", processUserInput(42));
console.log("Boolean input:", processUserInput(true));
console.log("Object input:", processUserInput({}));
```

### Step 3: Create a Main File

Create `src/index.ts`:

```typescript
// src/index.ts
import "./user-profile";

// Additional type examples
console.log("\n=== Additional Type Examples ===");

// Array types
const numbers: number[] = [1, 2, 3, 4, 5];
const strings: string[] = ["hello", "world", "typescript"];

// Tuple types
const coordinates: [number, number] = [10, 20];
const userInfo: [string, number, boolean] = ["Alice", 25, true];

// Function types
const mathOperations: {
  add: (a: number, b: number) => number;
  subtract: (a: number, b: number) => number;
  multiply: (a: number, b: number) => number;
} = {
  add: (a, b) => a + b,
  subtract: (a, b) => a - b,
  multiply: (a, b) => a * b,
};

console.log("Math operations:");
console.log("Add:", mathOperations.add(5, 3));
console.log("Subtract:", mathOperations.subtract(10, 4));
console.log("Multiply:", mathOperations.multiply(6, 7));

// Type assertions
const userInput = "42";
const numberInput = userInput as string;
const parsedNumber = parseInt(numberInput);

console.log("Parsed number:", parsedNumber);
```

### Step 4: Update tsconfig.json

Make sure your `tsconfig.json` includes:

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "commonjs",
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "declaration": true,
    "sourceMap": true
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist"]
}
```

### Step 5: Test Your Code

```bash
# Compile and run
npm run build
npm start

# Or run directly
npm run dev
```

### Step 6: Expected Output

```
=== User Profile Demo ===
Display Name: Alice Johnson (alice@example.com)
Is Admin: false
Can Access: true
Average Score: 89.6
Last Login: 2024-01-15
Hobbies: [ 'reading', 'swimming', 'coding', 'photography' ]
Updated Last Login: 2024-01-20

=== Type Safety Demo ===
Valid age: 28
String input: HELLO
Number input: 42
Boolean input: Yes
Object input: Unknown type

=== Additional Type Examples ===
Math operations:
Add: 8
Subtract: 6
Multiply: 42
Parsed number: 42
```

### Step 7: Bonus Challenges

1. Add more properties to the UserProfile interface
2. Create functions that validate user input
3. Add error handling with try-catch blocks
4. Create a function that filters users by role
5. Add a function that calculates user statistics
6. Create a type for user preferences

## 🧠 Reflection

When is it appropriate to use `any`?

**Think about:**

- What are the benefits of using specific types vs `any`?
- How does TypeScript's type inference help you write less code?
- What happens when you use `unknown` instead of `any`?
- How do types make your code more self-documenting?

**Write your answer here:**

```
[Your reflection goes here - just a few sentences about what you learned]
```

## 📖 Additional Reading

- [TypeScript Basic Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html)
- [TypeScript Type Inference](https://www.typescriptlang.org/docs/handbook/type-inference.html)
- [TypeScript Functions](https://www.typescriptlang.org/docs/handbook/2/functions.html)

## ✅ Success Criteria

- [ ] I understand how to specify types for variables
- [ ] I can use basic types: `string`, `number`, `boolean`
- [ ] I understand the difference between `any` and `unknown`
- [ ] I can work with arrays and tuples
- [ ] I can add type annotations to functions
- [ ] I understand TypeScript's type inference
- [ ] I successfully created a typed user profile
- [ ] I can debug type-related errors
- [ ] I understand when to use different types

## 🎉 Congratulations!

You've learned the basics of TypeScript's type system! You now know how to add type safety to your JavaScript code. Tomorrow we'll learn about interfaces and type aliases - powerful tools for defining the shape of your data!
