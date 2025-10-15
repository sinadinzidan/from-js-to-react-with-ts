# Day 19 — Type Narrowing & Guards

## 🎯 What You'll Learn Today

- How to safely check types at runtime in TypeScript
- How to use type guards to narrow down types
- How to handle union types and optional values safely
- How to create custom type guards for complex objects
- How to use type narrowing in real-world scenarios

## 📚 The Big Picture

Yesterday you learned about async/await in TypeScript using functional programming. Today you'll learn about **type narrowing and guards** - how to safely check what type something is at runtime and use that information to make your code more type-safe.

**Why do we need type narrowing?**

- **Union types**: When a variable can be multiple types (like `string | number`)
- **Optional values**: When something might be `undefined` or `null`
- **Runtime safety**: To avoid errors when working with unknown data
- **Better IntelliSense**: TypeScript can give you better autocomplete after narrowing

Think of type narrowing like a detective - you gather clues (type checks) to figure out exactly what type something is, so you can use it safely.

## 🔍 Step-by-Step Learning

### What Is Type Narrowing?

Type narrowing is when TypeScript "narrows down" the possible types of a variable based on runtime checks. It's like filtering a list - you start with many possibilities and end up with fewer, more specific ones.

**Real-world analogy:** A mystery box

- You have a box that might contain a book, a toy, or a tool
- You peek inside and see it's a book
- Now you know it's definitely a book, not a toy or tool
- You can safely use it as a book

### Basic Type Narrowing with `typeof`

**The simplest way to narrow types:**

```typescript
// Example 1: Basic typeof narrowing
function processValue(value: string | number) {
  // At this point, TypeScript knows value could be string OR number

  if (typeof value === "string") {
    // Now TypeScript knows value is definitely a string
    console.log(value.toUpperCase()); // ✅ Safe - strings have toUpperCase()
    console.log(value.length); // ✅ Safe - strings have length
  } else {
    // TypeScript knows value is definitely a number here
    console.log(value.toFixed(2)); // ✅ Safe - numbers have toFixed()
    console.log(value * 2); // ✅ Safe - numbers can be multiplied
  }
}

// Example 2: Multiple type checks
function formatValue(value: string | number | boolean) {
  if (typeof value === "string") {
    return `"${value}"`; // Add quotes around strings
  } else if (typeof value === "number") {
    return value.toFixed(2); // Format numbers to 2 decimal places
  } else {
    return value ? "true" : "false"; // Convert booleans to strings
  }
}
```

**What's happening here?**

- `typeof` checks the type at runtime
- TypeScript uses this information to narrow the type
- After the check, you can safely use type-specific methods

### Type Narrowing with `instanceof`

**For checking if something is an instance of a class:**

```typescript
// Example 1: Basic instanceof
class Dog {
  name: string;
  breed: string;

  constructor(name: string, breed: string) {
    this.name = name;
    this.breed = breed;
  }

  bark() {
    return "Woof!";
  }
}

class Cat {
  name: string;
  color: string;

  constructor(name: string, color: string) {
    this.name = name;
    this.color = color;
  }

  meow() {
    return "Meow!";
  }
}

function makeSound(animal: Dog | Cat) {
  if (animal instanceof Dog) {
    // TypeScript knows animal is a Dog
    console.log(animal.bark()); // ✅ Safe
    console.log(animal.breed); // ✅ Safe
  } else {
    // TypeScript knows animal is a Cat
    console.log(animal.meow()); // ✅ Safe
    console.log(animal.color); // ✅ Safe
  }
}
```

### Type Narrowing with `in` Operator

**For checking if an object has a specific property:**

```typescript
// Example 1: Using 'in' to check properties
interface Bird {
  name: string;
  canFly: boolean;
  fly(): string;
}

interface Fish {
  name: string;
  canSwim: boolean;
  swim(): string;
}

function moveAnimal(animal: Bird | Fish) {
  if ("canFly" in animal) {
    // TypeScript knows animal is a Bird
    console.log(animal.fly()); // ✅ Safe
  } else {
    // TypeScript knows animal is a Fish
    console.log(animal.swim()); // ✅ Safe
  }
}

// Example 2: Checking for optional properties
interface User {
  name: string;
  email?: string; // Optional property
  age?: number; // Optional property
}

function displayUser(user: User) {
  console.log(`Name: ${user.name}`);

  if ("email" in user) {
    // TypeScript knows email exists
    console.log(`Email: ${user.email}`); // ✅ Safe
  }

  if ("age" in user) {
    // TypeScript knows age exists
    console.log(`Age: ${user.age}`); // ✅ Safe
  }
}
```

### Type Narrowing with Truthiness

**For checking if values are truthy or falsy:**

```typescript
// Example 1: Checking for truthy values
function processOptionalString(value: string | undefined | null) {
  if (value) {
    // TypeScript knows value is a non-empty string
    console.log(value.toUpperCase()); // ✅ Safe
    console.log(value.length); // ✅ Safe
  } else {
    // TypeScript knows value is undefined, null, or empty string
    console.log("No value provided");
  }
}

// Example 2: Checking for null/undefined specifically
function processValue(value: string | null | undefined) {
  if (value !== null && value !== undefined) {
    // TypeScript knows value is definitely a string
    console.log(value.toUpperCase()); // ✅ Safe
  }

  // Alternative: using nullish coalescing
  const safeValue = value ?? "default";
  console.log(safeValue.toUpperCase()); // ✅ Safe
}
```

## 🛡️ Custom Type Guards

**What are type guards?**
Type guards are functions that return a boolean and help TypeScript understand what type something is. They're like custom detectives that you create to check types.

### Creating Simple Type Guards

```typescript
// Example 1: Simple type guard function
function isString(value: unknown): value is string {
  return typeof value === "string";
}

function isNumber(value: unknown): value is number {
  return typeof value === "number";
}

// Using the type guards
function processUnknownValue(value: unknown) {
  if (isString(value)) {
    // TypeScript knows value is a string
    console.log(value.toUpperCase()); // ✅ Safe
  } else if (isNumber(value)) {
    // TypeScript knows value is a number
    console.log(value.toFixed(2)); // ✅ Safe
  } else {
    console.log("Unknown type");
  }
}
```

### Creating Complex Type Guards

```typescript
// Example 1: Type guard for objects
interface User {
  name: string;
  email: string;
  age: number;
}

interface Admin {
  name: string;
  email: string;
  permissions: string[];
}

function isUser(obj: any): obj is User {
  return (
    typeof obj === "object" &&
    obj !== null &&
    typeof obj.name === "string" &&
    typeof obj.email === "string" &&
    typeof obj.age === "number"
  );
}

function isAdmin(obj: any): obj is Admin {
  return (
    typeof obj === "object" &&
    obj !== null &&
    typeof obj.name === "string" &&
    typeof obj.email === "string" &&
    Array.isArray(obj.permissions)
  );
}

// Using the type guards
function processPerson(person: unknown) {
  if (isUser(person)) {
    // TypeScript knows person is a User
    console.log(`User: ${person.name}, Age: ${person.age}`);
  } else if (isAdmin(person)) {
    // TypeScript knows person is an Admin
    console.log(
      `Admin: ${person.name}, Permissions: ${person.permissions.length}`
    );
  } else {
    console.log("Unknown person type");
  }
}
```

### Type Guards with Union Types

```typescript
// Example 1: Type guard for union types
type Status = "loading" | "success" | "error";

function isStatus(value: unknown): value is Status {
  return value === "loading" || value === "success" || value === "error";
}

// Example 2: Type guard for API responses
interface ApiResponse<T> {
  data: T;
  status: "success";
}

interface ApiError {
  error: string;
  status: "error";
}

function isApiResponse<T>(
  response: ApiResponse<T> | ApiError
): response is ApiResponse<T> {
  return response.status === "success";
}

function handleApiResponse(response: ApiResponse<User> | ApiError) {
  if (isApiResponse(response)) {
    // TypeScript knows response is ApiResponse<User>
    console.log(response.data.name); // ✅ Safe
  } else {
    // TypeScript knows response is ApiError
    console.log(response.error); // ✅ Safe
  }
}
```

## 🔍 Discriminated Unions

**What are discriminated unions?**
Discriminated unions are union types where each member has a common property (the "discriminant") that helps TypeScript figure out which type it is.

```typescript
// Example 1: Basic discriminated union
interface LoadingState {
  status: "loading";
}

interface SuccessState {
  status: "success";
  data: string;
}

interface ErrorState {
  status: "error";
  error: string;
}

type AppState = LoadingState | SuccessState | ErrorState;

function handleState(state: AppState) {
  switch (state.status) {
    case "loading":
      // TypeScript knows state is LoadingState
      console.log("Loading...");
      break;
    case "success":
      // TypeScript knows state is SuccessState
      console.log("Data:", state.data); // ✅ Safe
      break;
    case "error":
      // TypeScript knows state is ErrorState
      console.log("Error:", state.error); // ✅ Safe
      break;
  }
}
```

## 💻 Task: Type-Safe Data Validator

Build a type-safe data validator that can handle different types of input and validate them safely.

### Step 1: Understanding the Task

We want to create a system that:

1. Takes unknown data from external sources (APIs, user input, etc.)
2. Validates the data and narrows it to specific types
3. Handles errors gracefully
4. Provides type safety throughout the process

### Step 2: Create the Data Types

Create `src/types.ts`:

```typescript
// src/types.ts

// Basic data types
export interface User {
  id: number;
  name: string;
  email: string;
  age: number;
  isActive: boolean;
}

export interface Product {
  id: number;
  name: string;
  price: number;
  category: string;
  inStock: boolean;
}

export interface Order {
  id: number;
  userId: number;
  products: number[];
  total: number;
  status: "pending" | "processing" | "shipped" | "delivered" | "cancelled";
  createdAt: string;
}

// API response types
export interface ApiResponse<T> {
  success: true;
  data: T;
  message: string;
}

export interface ApiError {
  success: false;
  error: string;
  code: number;
}

export type ApiResult<T> = ApiResponse<T> | ApiError;

// Validation result types
export interface ValidationSuccess<T> {
  isValid: true;
  data: T;
}

export interface ValidationError {
  isValid: false;
  errors: string[];
}

export type ValidationResult<T> = ValidationSuccess<T> | ValidationError;
```

### Step 3: Create Type Guards

Create `src/type-guards.ts`:

```typescript
// src/type-guards.ts
import { User, Product, Order, ApiResponse, ApiError } from "./types";

// Basic type guards
export function isString(value: unknown): value is string {
  return typeof value === "string" && value.length > 0;
}

export function isNumber(value: unknown): value is number {
  return typeof value === "number" && !isNaN(value);
}

export function isBoolean(value: unknown): value is boolean {
  return typeof value === "boolean";
}

export function isObject(value: unknown): value is Record<string, unknown> {
  return typeof value === "object" && value !== null && !Array.isArray(value);
}

export function isArray(value: unknown): value is unknown[] {
  return Array.isArray(value);
}

// Complex type guards
export function isUser(value: unknown): value is User {
  if (!isObject(value)) return false;

  return (
    isNumber(value.id) &&
    isString(value.name) &&
    isString(value.email) &&
    isNumber(value.age) &&
    isBoolean(value.isActive)
  );
}

export function isProduct(value: unknown): value is Product {
  if (!isObject(value)) return false;

  return (
    isNumber(value.id) &&
    isString(value.name) &&
    isNumber(value.price) &&
    isString(value.category) &&
    isBoolean(value.inStock)
  );
}

export function isOrder(value: unknown): value is Order {
  if (!isObject(value)) return false;

  const validStatuses = [
    "pending",
    "processing",
    "shipped",
    "delivered",
    "cancelled",
  ];

  return (
    isNumber(value.id) &&
    isNumber(value.userId) &&
    isArray(value.products) &&
    isNumber(value.total) &&
    isString(value.status) &&
    validStatuses.includes(value.status) &&
    isString(value.createdAt)
  );
}

// API response type guards
export function isApiResponse<T>(value: unknown): value is ApiResponse<T> {
  if (!isObject(value)) return false;

  return value.success === true && "data" in value && isString(value.message);
}

export function isApiError(value: unknown): value is ApiError {
  if (!isObject(value)) return false;

  return (
    value.success === false && isString(value.error) && isNumber(value.code)
  );
}
```

### Step 4: Create the Validator

Create `src/validator.ts`:

```typescript
// src/validator.ts
import { User, Product, Order, ValidationResult } from "./types";
import { isUser, isProduct, isOrder } from "./type-guards";

// Generic validator function
export function validateData<T>(
  data: unknown,
  typeGuard: (value: unknown) => value is T,
  typeName: string
): ValidationResult<T> {
  if (typeGuard(data)) {
    return {
      isValid: true,
      data: data,
    };
  } else {
    return {
      isValid: false,
      errors: [`Invalid ${typeName} data`],
    };
  }
}

// Specific validators
export function validateUser(data: unknown): ValidationResult<User> {
  return validateData(data, isUser, "User");
}

export function validateProduct(data: unknown): ValidationResult<Product> {
  return validateData(data, isProduct, "Product");
}

export function validateOrder(data: unknown): ValidationResult<Order> {
  return validateData(data, isOrder, "Order");
}

// Array validators
export function validateUserArray(data: unknown): ValidationResult<User[]> {
  if (!Array.isArray(data)) {
    return {
      isValid: false,
      errors: ["Expected an array"],
    };
  }

  const errors: string[] = [];
  const validUsers: User[] = [];

  data.forEach((item, index) => {
    const result = validateUser(item);
    if (result.isValid) {
      validUsers.push(result.data);
    } else {
      errors.push(`Item ${index}: ${result.errors.join(", ")}`);
    }
  });

  if (errors.length > 0) {
    return {
      isValid: false,
      errors,
    };
  }

  return {
    isValid: true,
    data: validUsers,
  };
}
```

### Step 5: Create the Main Application

Create `src/index.ts`:

```typescript
// src/index.ts
import {
  validateUser,
  validateProduct,
  validateOrder,
  validateUserArray,
} from "./validator";
import { isApiResponse, isApiError } from "./type-guards";

console.log("=== Type-Safe Data Validator Demo ===\n");

// Example 1: Valid user data
console.log("=== Example 1: Valid User Data ===");
const validUserData = {
  id: 1,
  name: "John Doe",
  email: "john@example.com",
  age: 30,
  isActive: true,
};

const userResult = validateUser(validUserData);
if (userResult.isValid) {
  console.log("✅ Valid user:", userResult.data.name);
  console.log("Email:", userResult.data.email);
} else {
  console.log("❌ Invalid user:", userResult.errors);
}

// Example 2: Invalid user data
console.log("\n=== Example 2: Invalid User Data ===");
const invalidUserData = {
  id: "not-a-number",
  name: "Jane Doe",
  email: "jane@example.com",
  age: 25,
  isActive: true,
};

const invalidUserResult = validateUser(invalidUserData);
if (invalidUserResult.isValid) {
  console.log("✅ Valid user:", invalidUserResult.data.name);
} else {
  console.log("❌ Invalid user:", invalidUserResult.errors);
}

// Example 3: Valid product data
console.log("\n=== Example 3: Valid Product Data ===");
const validProductData = {
  id: 1,
  name: "Laptop",
  price: 999.99,
  category: "Electronics",
  inStock: true,
};

const productResult = validateProduct(validProductData);
if (productResult.isValid) {
  console.log("✅ Valid product:", productResult.data.name);
  console.log("Price: $", productResult.data.price);
} else {
  console.log("❌ Invalid product:", productResult.errors);
}

// Example 4: Valid order data
console.log("\n=== Example 4: Valid Order Data ===");
const validOrderData = {
  id: 1,
  userId: 1,
  products: [1, 2, 3],
  total: 1299.99,
  status: "pending",
  createdAt: "2023-01-01T00:00:00Z",
};

const orderResult = validateOrder(validOrderData);
if (orderResult.isValid) {
  console.log("✅ Valid order:", orderResult.data.id);
  console.log("Status:", orderResult.data.status);
  console.log("Total: $", orderResult.data.total);
} else {
  console.log("❌ Invalid order:", orderResult.errors);
}

// Example 5: Array validation
console.log("\n=== Example 5: Array Validation ===");
const userArrayData = [
  {
    id: 1,
    name: "Alice",
    email: "alice@example.com",
    age: 28,
    isActive: true,
  },
  {
    id: 2,
    name: "Bob",
    email: "bob@example.com",
    age: 32,
    isActive: false,
  },
];

const arrayResult = validateUserArray(userArrayData);
if (arrayResult.isValid) {
  console.log("✅ Valid user array:", arrayResult.data.length, "users");
  arrayResult.data.forEach((user) => {
    console.log(`  - ${user.name} (${user.email})`);
  });
} else {
  console.log("❌ Invalid user array:", arrayResult.errors);
}

// Example 6: API response handling
console.log("\n=== Example 6: API Response Handling ===");
function handleApiResponse(response: unknown) {
  if (isApiResponse(response)) {
    console.log("✅ API Success:", response.message);
    console.log("Data:", response.data);
  } else if (isApiError(response)) {
    console.log("❌ API Error:", response.error);
    console.log("Code:", response.code);
  } else {
    console.log("❓ Unknown response type");
  }
}

// Test with success response
const successResponse = {
  success: true,
  data: { message: "Hello World" },
  message: "Request successful",
};

handleApiResponse(successResponse);

// Test with error response
const errorResponse = {
  success: false,
  error: "Not found",
  code: 404,
};

handleApiResponse(errorResponse);

// Example 7: Type narrowing in practice
console.log("\n=== Example 7: Type Narrowing in Practice ===");
function processUnknownData(data: unknown) {
  console.log("Processing unknown data...");

  // Type narrowing with typeof
  if (typeof data === "string") {
    console.log("String data:", data.toUpperCase());
  } else if (typeof data === "number") {
    console.log("Number data:", data.toFixed(2));
  } else if (typeof data === "boolean") {
    console.log("Boolean data:", data ? "true" : "false");
  } else if (Array.isArray(data)) {
    console.log("Array data:", data.length, "items");
  } else if (data && typeof data === "object") {
    console.log("Object data:", Object.keys(data).length, "properties");
  } else {
    console.log("Unknown data type");
  }
}

// Test with different data types
processUnknownData("Hello World");
processUnknownData(42);
processUnknownData(true);
processUnknownData([1, 2, 3]);
processUnknownData({ name: "John", age: 30 });
processUnknownData(null);
```

### Step 6: Test Your Application

```bash
# Compile and run
npm run build
npm start

# Or run directly
npm run dev
```

### Step 7: Expected Output

```
=== Type-Safe Data Validator Demo ===

=== Example 1: Valid User Data ===
✅ Valid user: John Doe
Email: john@example.com

=== Example 2: Invalid User Data ===
❌ Invalid user: ["Invalid User data"]

=== Example 3: Valid Product Data ===
✅ Valid product: Laptop
Price: $ 999.99

=== Example 4: Valid Order Data ===
✅ Valid order: 1
Status: pending
Total: $ 1299.99

=== Example 5: Array Validation ===
✅ Valid user array: 2 users
  - Alice (alice@example.com)
  - Bob (bob@example.com)

=== Example 6: API Response Handling ===
✅ API Success: Request successful
Data: { message: "Hello World" }
❌ API Error: Not found
Code: 404

=== Example 7: Type Narrowing in Practice ===
Processing unknown data...
String data: HELLO WORLD
Number data: 42.00
Boolean data: true
Array data: 3 items
Object data: 2 properties
Unknown data type
```

## 🔄 Type Narrowing vs Type Guards: A Comparison

**Let's compare different approaches to type narrowing:**

### Built-in Type Narrowing (Simple)

```typescript
function processValue(value: string | number) {
  if (typeof value === "string") {
    // TypeScript automatically narrows the type
    console.log(value.toUpperCase());
  } else {
    console.log(value.toFixed(2));
  }
}
```

### Custom Type Guards (Complex)

```typescript
function isString(value: unknown): value is string {
  return typeof value === "string";
}

function processValue(value: unknown) {
  if (isString(value)) {
    // TypeScript knows value is string
    console.log(value.toUpperCase());
  }
}
```

### Key Differences:

| Approach                 | When to Use                        | Pros                     | Cons                   |
| ------------------------ | ---------------------------------- | ------------------------ | ---------------------- |
| **Built-in**             | Simple types, union types          | Automatic, no extra code | Limited to basic types |
| **Custom Guards**        | Complex objects, unknown data      | Reusable, flexible       | More code to write     |
| **Discriminated Unions** | Related types with common property | Very safe, clear intent  | Requires planning      |

## 🧠 Reflection

How does type narrowing help with type safety?

**Think about:**

- What are the benefits of type narrowing in TypeScript?
- When would you use custom type guards vs built-in narrowing?
- How does type narrowing improve code reliability?
- What are the trade-offs between different narrowing approaches?
- How can type guards help with external data validation?

**Write your answer here:**

```
[Your reflection goes here - just a few sentences about what you learned about type narrowing and guards]
```

## 📖 Additional Reading

- [TypeScript Type Narrowing](https://www.typescriptlang.org/docs/handbook/2/narrowing.html)
- [TypeScript Type Guards](https://www.typescriptlang.org/docs/handbook/2/narrowing.html#using-type-predicates)
- [TypeScript Discriminated Unions](https://www.typescriptlang.org/docs/handbook/2/narrowing.html#discriminated-unions)

## ✅ Success Criteria

- [ ] I understand how to use `typeof` for basic type narrowing
- [ ] I can create custom type guards for complex objects
- [ ] I understand how discriminated unions work
- [ ] I can safely handle union types and optional values
- [ ] I can validate external data using type guards
- [ ] I understand when to use different narrowing approaches
- [ ] I successfully created a type-safe data validator
- [ ] I can debug type-related issues using narrowing
- [ ] I understand the benefits of type narrowing for safety

## 🎯 Key Takeaways for Beginners

**What you've learned today:**

1. **Type Narrowing Basics**:

   - Using `typeof` for basic type checks
   - Using `instanceof` for class instances
   - Using `in` operator for property checks
   - Using truthiness for null/undefined checks

2. **Custom Type Guards**:

   - Creating reusable type guard functions
   - Using type predicates (`value is Type`)
   - Validating complex objects safely
   - Building type-safe validators

3. **Real-World Applications**:
   - **API validation**: Safely handle data from external sources
   - **Form validation**: Check user input before processing
   - **Error handling**: Narrow error types for better handling
   - **Data transformation**: Safely convert between types

**When to use type narrowing:**

- ✅ Working with union types (`string | number`)
- ✅ Handling optional values (`string | undefined`)
- ✅ Validating external data (APIs, user input)
- ✅ Building type-safe parsers and validators

**When you might not need it:**

- ❌ Working with known, simple types
- ❌ When you're certain about the data type
- ❌ For performance-critical code (type checks have overhead)

## 🎉 Congratulations!

You've learned how to use type narrowing and guards in TypeScript! You now understand how to safely check types at runtime and use that information to make your code more type-safe and reliable.

**Remember**: Type narrowing is about being a good detective - gather clues (type checks) to figure out exactly what you're working with, then use that knowledge to write safer, more reliable code.

Tomorrow we'll work on a TypeScript review project - putting everything you've learned together into a real application!
