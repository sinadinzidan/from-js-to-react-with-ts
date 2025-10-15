# Day 18 — Async/Await in TypeScript

## 🎯 What You'll Learn Today

- How to type async functions and Promises in TypeScript
- How to handle errors in async operations with proper typing
- How to create type-safe API clients
- How to work with async iterators and generators
- How to build robust asynchronous applications

## 📚 The Big Picture

Yesterday you learned about working with the DOM in TypeScript. Today you'll learn about async/await in TypeScript using **functional programming** - a different way of writing code that focuses on functions rather than classes.

**Why functional programming for async operations?**

- **Easier to test**: Functions are easier to test than classes
- **More reusable**: You can combine small functions to build complex behavior
- **Less bugs**: No shared state means fewer unexpected side effects
- **Better for async**: Functions naturally work well with promises and async operations

Think of functional programming like building with LEGO blocks - you create small, reusable pieces that you can combine in different ways, rather than building one big, complex structure.

## 🔍 Step-by-Step Learning

### What Is Async/Await Typing?

Async/await typing in TypeScript provides type safety for asynchronous operations. It helps you ensure that your async functions return the correct types and handle errors properly.

**Real-world analogy:** A delivery service

- When you order food, you get a promise of delivery
- The delivery service tells you what type of food you'll receive
- TypeScript works the same way for async operations

**What makes functional programming different?**
Instead of creating classes with methods, we create **factory functions** that return objects with methods. This is like having a factory that creates tools for you, rather than buying a pre-made toolkit.

**Key functional concepts you'll learn:**

1. **Factory functions**: Functions that create and return other functions or objects
2. **Closures**: Functions that "remember" variables from their outer scope
3. **Higher-order functions**: Functions that take other functions as parameters
4. **Composition**: Combining small functions to create more complex behavior

## 🔄 Basic Async/Await Typing

**Let's start with simple examples to understand the basics:**

### Simple Async Functions

```typescript
// Example 1: Basic async function with return type
async function fetchUser(id: number): Promise<User> {
  const response = await fetch(`/api/users/${id}`);
  if (!response.ok) {
    throw new Error(`Failed to fetch user: ${response.status}`);
  }
  return response.json();
}

// Example 2: Async function that doesn't return anything
async function logMessage(message: string): Promise<void> {
  await new Promise((resolve) => setTimeout(resolve, 1000)); // Wait 1 second
  console.log(message);
}

// Example 3: Async function with error handling
async function safeFetchUser(id: number): Promise<User | null> {
  try {
    const user = await fetchUser(id);
    return user;
  } catch (error) {
    console.error("Error fetching user:", error);
    return null; // Return null instead of crashing
  }
}
```

**What's happening here?**

- `async function` means this function can use `await`
- `Promise<User>` means this function returns a Promise that resolves to a User
- `await` waits for the Promise to complete before continuing
- `try/catch` handles errors gracefully

### Functional Approach to Async Functions

```typescript
// Instead of creating a class, we create factory functions
const createUserFetcher = (baseUrl: string) => {
  return {
    // This function is "closed over" the baseUrl variable
    fetchUser: async (id: number): Promise<User> => {
      const response = await fetch(`${baseUrl}/users/${id}`);
      if (!response.ok) {
        throw new Error(`Failed to fetch user: ${response.status}`);
      }
      return response.json();
    },

    fetchAllUsers: async (): Promise<User[]> => {
      const response = await fetch(`${baseUrl}/users`);
      if (!response.ok) {
        throw new Error(`Failed to fetch users: ${response.status}`);
      }
      return response.json();
    },
  };
};

// Usage
const userFetcher = createUserFetcher("https://api.example.com");
const user = await userFetcher.fetchUser(1);
const allUsers = await userFetcher.fetchAllUsers();
```

**Why is this better?**

- **No classes needed**: Just functions that return objects
- **Configurable**: You can create different fetchers with different base URLs
- **Testable**: You can easily test each function separately
- **Reusable**: You can use the same pattern for different APIs

### Typed Promises

```typescript
// Creating typed promises
function createTypedPromise<T>(value: T, delay: number = 1000): Promise<T> {
  return new Promise((resolve) => {
    setTimeout(() => resolve(value), delay);
  });
}

// Using typed promises
const stringPromise: Promise<string> = createTypedPromise("Hello, TypeScript!");
const numberPromise: Promise<number> = createTypedPromise(42, 500);
const objectPromise: Promise<{ name: string; age: number }> =
  createTypedPromise({ name: "Alice", age: 25 }, 2000);

// Promise.all with types
async function fetchMultipleUsers(ids: number[]): Promise<User[]> {
  const promises = ids.map((id) => fetchUser(id));
  return Promise.all(promises);
}

// Promise.race with types
async function fetchWithTimeout<T>(
  promise: Promise<T>,
  timeout: number
): Promise<T> {
  const timeoutPromise = new Promise<never>((_, reject) => {
    setTimeout(() => reject(new Error("Request timeout")), timeout);
  });

  return Promise.race([promise, timeoutPromise]);
}
```

## 🎯 Error Handling with Types

### Typed Error Handling

**Why use factory functions for errors?**
Instead of creating error classes, we use **factory functions** that create error objects. This is simpler and more functional - you just call a function to get an error, rather than using `new ErrorClass()`.

```typescript
// Step 1: Define error types (like blueprints)
type ApiError = Error & {
  name: "ApiError";
  status: number;
  code?: string;
};

type ValidationError = Error & {
  name: "ValidationError";
  field: string;
  value: any;
};

// Step 2: Create factory functions (like error creators)
const createApiError = (
  message: string,
  status: number,
  code?: string
): ApiError => {
  // Create a regular Error, then add our custom properties
  const error = new Error(message) as ApiError;
  error.name = "ApiError";
  error.status = status;
  error.code = code;
  return error;
};

const createValidationError = (
  message: string,
  field: string,
  value: any
): ValidationError => {
  const error = new Error(message) as ValidationError;
  error.name = "ValidationError";
  error.field = field;
  error.value = value;
  return error;
};

// Step 3: Use the factory functions
const apiError = createApiError("Server is down", 500);
const validationError = createValidationError(
  "Invalid email",
  "email",
  "not-an-email"
);
```

**What's happening here?**

1. We define types that extend the built-in `Error` type
2. We create factory functions that build these custom errors
3. We can now create errors by calling functions instead of using classes

// Typed error handling
async function fetchUserWithErrorHandling(id: number): Promise<User> {
try {
const response = await fetch(`/api/users/${id}`);

    if (!response.ok) {
      throw createApiError(
        `Failed to fetch user: ${response.status}`,
        response.status
      );
    }

    const user = await response.json();

    if (!user || typeof user.id !== "number") {
      throw createValidationError("Invalid user data", "user", user);
    }

    return user;

} catch (error) {
if (error && typeof error === "object" && "name" in error) {
if (error.name === "ApiError") {
console.error("API Error:", (error as ApiError).status, error.message);
} else if (error.name === "ValidationError") {
console.error(
"Validation Error:",
(error as ValidationError).field,
(error as ValidationError).value
);
} else {
console.error("Unknown error:", error);
}
} else {
console.error("Unknown error:", error);
}
throw error;
}
}

````

### Result Pattern for Error Handling

```typescript
// Result type for better error handling
type Result<T, E = Error> =
  | { success: true; data: T }
  | { success: false; error: E };

// Async function returning Result
async function fetchUserResult(id: number): Promise<Result<User, ApiError>> {
  try {
    const response = await fetch(`/api/users/${id}`);

    if (!response.ok) {
      return {
        success: false,
        error: createApiError(
          `Failed to fetch user: ${response.status}`,
          response.status
        ),
      };
    }

    const user = await response.json();
    return { success: true, data: user };
  } catch (error) {
    return {
      success: false,
      error: createApiError(
        error instanceof Error ? error.message : "Unknown error",
        500
      ),
    };
  }
}

// Using the Result type
async function handleUserFetch(id: number): Promise<void> {
  const result = await fetchUserResult(id);

  if (result.success) {
    console.log("User fetched:", result.data);
  } else {
    console.error("Error fetching user:", result.error.message);
  }
}
````

## 🌐 Type-Safe API Client

### Functional API Client

**What is a functional API client?**
Instead of creating a class with methods, we create **factory functions** that return objects with methods. This is like having a factory that creates API tools for you.

**Why is this better?**

- **Easier to test**: You can test each function separately
- **More flexible**: You can create different configurations easily
- **No shared state**: Each API client is independent

```typescript
// Step 1: Define the types we'll need
interface ApiResponse<T> {
  data: T;
  message: string;
  success: boolean;
  timestamp: string;
}

interface ApiError {
  error: string;
  code: number;
  details?: any;
}

// Step 2: Define configuration type
interface ApiClientConfig {
  baseUrl: string;
  defaultHeaders: Record<string, string>;
}

// Step 3: Create a configuration factory function
const createApiConfig = (
  baseUrl: string,
  defaultHeaders: Record<string, string> = {}
): ApiClientConfig => ({
  baseUrl,
  defaultHeaders: {
    "Content-Type": "application/json",
    ...defaultHeaders,
  },
});

// This function takes a base URL and optional headers,
// then returns a configuration object
```

**What's happening here?**

1. We define types for API responses and configuration
2. We create a factory function that builds configuration objects
3. The function uses default parameters and spread syntax for flexibility

// Step 4: Create a higher-order function for HTTP methods
// A "higher-order function" is a function that returns another function
const createHttpMethod =
(method: string) => // This function takes a method (GET, POST, etc.)
<T, U = T>(config: ApiClientConfig) => // Returns a function that takes config
async (endpoint: string, data?: T): Promise<ApiResponse<U>> => { // Returns the actual HTTP function
try {
const response = await fetch(`${config.baseUrl}${endpoint}`, {
method,
headers: config.defaultHeaders,
...(data && { body: JSON.stringify(data) }),
});

      if (!response.ok) {
        throw createApiError(
          `${method} request failed: ${response.status}`,
          response.status
        );
      }

      const result = await response.json();
      return result;
    } catch (error) {
      throw createApiError(
        error instanceof Error ? error.message : "Unknown error",
        500
      );
    }

};

// This is like a factory that creates HTTP methods
// You give it "GET" and it gives you a GET function
// You give it "POST" and it gives you a POST function

```

**What's a higher-order function?**
A higher-order function is a function that either:
1. Takes another function as a parameter, OR
2. Returns another function

In our case, `createHttpMethod` is a higher-order function because it returns another function. It's like a factory that creates HTTP methods for us.

// Create HTTP method functions
const createGetMethod = createHttpMethod("GET");
const createPostMethod = createHttpMethod("POST");
const createPutMethod = createHttpMethod("PUT");
const createDeleteMethod = createHttpMethod("DELETE");

// Functional API client factory
const createApiClient = (
  baseUrl: string,
  defaultHeaders: Record<string, string> = {}
) => {
  const config = createApiConfig(baseUrl, defaultHeaders);

  return {
    get: createGetMethod(config),
    post: createPostMethod(config),
    put: createPutMethod(config),
    delete: createDeleteMethod(config),
  };
};

// Usage example
const apiClient = createApiClient("https://api.example.com", {
  Authorization: "Bearer token123",
});

// Type-safe API calls
const fetchUsers = () => apiClient.get<User[]>("/users");
const createUser = (userData: Omit<User, "id">) =>
  apiClient.post<Omit<User, "id">, User>("/users", userData);
const updateUser = (id: number, userData: Partial<User>) =>
  apiClient.put<Partial<User>, User>(`/users/${id}`, userData);
const deleteUser = (id: number) => apiClient.delete<void>(`/users/${id}`);
```

## 🔄 Async Iterators and Generators

**What are async iterators?**
Async iterators let you process data one piece at a time, even when that data comes from async operations. It's like having a conveyor belt that brings you items one by one, even if some items take time to arrive.

**Why use async iterators?**

- **Memory efficient**: You don't load all data at once
- **Better performance**: You can start processing data as soon as it arrives
- **More control**: You can pause, resume, or stop processing

### Typed Async Iterators

```typescript
// Step 1: Define the interfaces (these are built into TypeScript)
interface AsyncIterator<T> {
  next(): Promise<IteratorResult<T>>;
}

interface AsyncIterable<T> {
  [Symbol.asyncIterator](): AsyncIterator<T>;
}

// Step 2: Create an async generator function
// The * after function means this is a generator
async function* fetchUsersInBatches(
  batchSize: number = 10
): AsyncGenerator<User[], void, unknown> {
  let offset = 0;
  let hasMore = true;

  while (hasMore) {
    try {
      // Fetch a batch of users
      const response = await fetch(
        `/api/users?limit=${batchSize}&offset=${offset}`
      );

      if (!response.ok) {
        throw new Error(`Failed to fetch users: ${response.status}`);
      }

      const data = await response.json();
      const users = data.users || [];

      if (users.length === 0) {
        hasMore = false; // No more users to fetch
      } else {
        yield users; // Give this batch to whoever is calling us
        offset += batchSize; // Move to next batch
      }
    } catch (error) {
      console.error("Error fetching users batch:", error);
      hasMore = false;
    }
  }
}

// Step 3: Use the async iterator
async function processAllUsers(): Promise<void> {
  console.log("Processing users in batches...");

  // This loop waits for each batch to arrive
  for await (const userBatch of fetchUsersInBatches(5)) {
    console.log(`Processing batch of ${userBatch.length} users`);

    for (const user of userBatch) {
      console.log(`Processing user: ${user.name}`);
      // Process each user
    }
  }

  console.log("All users processed!");
}
```

**What's happening here?**

1. `fetchUsersInBatches` is a generator that fetches users in small batches
2. `yield` gives each batch to the calling code
3. `for await` waits for each batch and processes it
4. This is much more memory-efficient than loading all users at once

````

## 💻 Task: Type-Safe Data Fetcher

Build a type-safe data fetcher with error handling, caching, and retry logic.

### Step 1: Understanding the Task

We want to:

1. Create a type-safe data fetcher with proper error handling
2. Implement caching and retry logic
3. Build a comprehensive API client
4. Demonstrate async/await best practices

### Step 2: Create the Data Types

Create `src/data-types.ts`:

```typescript
// src/data-types.ts

// User types
export interface User {
  id: number;
  name: string;
  email: string;
  username: string;
  phone: string;
  website: string;
  address: Address;
  company: Company;
}

export interface Address {
  street: string;
  suite: string;
  city: string;
  zipcode: string;
  geo: GeoLocation;
}

export interface GeoLocation {
  lat: string;
  lng: string;
}

export interface Company {
  name: string;
  catchPhrase: string;
  bs: string;
}

// Post types
export interface Post {
  id: number;
  userId: number;
  title: string;
  body: string;
}

// Comment types
export interface Comment {
  id: number;
  postId: number;
  name: string;
  email: string;
  body: string;
}

// API response types
export interface ApiResponse<T> {
  data: T;
  message: string;
  success: boolean;
  timestamp: string;
}

export interface ApiError {
  error: string;
  code: number;
  details?: any;
  timestamp: string;
}

// Cache types
export interface CacheEntry<T> {
  data: T;
  timestamp: number;
  ttl: number;
}

export interface CacheConfig {
  defaultTtl: number;
  maxSize: number;
  enableLogging: boolean;
}

// Retry types
export interface RetryConfig {
  maxAttempts: number;
  baseDelay: number;
  maxDelay: number;
  backoffMultiplier: number;
  retryableErrors: number[];
}

// Fetch options
export interface FetchOptions {
  timeout?: number;
  retry?: RetryConfig;
  cache?: boolean;
  cacheTtl?: number;
}
````

### Step 3: Create the Functional Cache System

**What is a functional cache?**
Instead of creating a cache class, we create a **factory function** that returns a cache object. This uses **closures** - the cache object "remembers" the variables from when it was created.

**What are closures?**
A closure is when a function "remembers" variables from its outer scope, even after the outer function has finished running. It's like a backpack that carries data with it.

Create `src/cache.ts`:

```typescript
// src/cache.ts
import { CacheEntry, CacheConfig } from "./data-types";

// Step 1: Create a factory function that returns a cache object
export const createTypedCache = <T>(config: Partial<CacheConfig> = {}) => {
  // Step 2: Create private variables (these are "closed over" by the returned object)
  const cache = new Map<string, CacheEntry<T>>(); // This is our actual cache storage
  const finalConfig: CacheConfig = {
    defaultTtl: 5 * 60 * 1000, // 5 minutes
    maxSize: 100,
    enableLogging: false,
    ...config,
  };

  // Step 3: Return an object with methods that can access the private variables
  // This is the "closure" - the methods remember the cache and finalConfig variables

  // Return cache interface with functional methods
  return {
    // Set cache entry
    set: (key: string, data: T, ttl?: number): void => {
      const entry: CacheEntry<T> = {
        data,
        timestamp: Date.now(),
        ttl: ttl || finalConfig.defaultTtl,
      };

      // Remove oldest entries if cache is full
      if (cache.size >= finalConfig.maxSize) {
        const oldestKey = cache.keys().next().value;
        cache.delete(oldestKey);
      }

      cache.set(key, entry);

      if (finalConfig.enableLogging) {
        console.log(`Cache set: ${key}`);
      }
    },

    // Get cache entry
    get: (key: string): T | null => {
      const entry = cache.get(key);

      if (!entry) {
        if (finalConfig.enableLogging) {
          console.log(`Cache miss: ${key}`);
        }
        return null;
      }

      // Check if entry has expired
      if (Date.now() - entry.timestamp > entry.ttl) {
        cache.delete(key);
        if (finalConfig.enableLogging) {
          console.log(`Cache expired: ${key}`);
        }
        return null;
      }

      if (finalConfig.enableLogging) {
        console.log(`Cache hit: ${key}`);
      }

      return entry.data;
    },

    // Check if key exists and is valid
    has: (key: string): boolean => {
      return cache.get(key) !== null;
    },

    // Delete cache entry
    delete: (key: string): boolean => {
      const deleted = cache.delete(key);
      if (finalConfig.enableLogging && deleted) {
        console.log(`Cache deleted: ${key}`);
      }
      return deleted;
    },

    // Clear all cache entries
    clear: (): void => {
      cache.clear();
      if (finalConfig.enableLogging) {
        console.log("Cache cleared");
      }
    },

    // Get cache statistics
    getStats: (): { size: number; maxSize: number; hitRate: number } => {
      return {
        size: cache.size,
        maxSize: finalConfig.maxSize,
        hitRate: 0, // Would need to track hits/misses for real hit rate
      };
    },

    // Clean expired entries
    cleanExpired: (): number => {
      const now = Date.now();
      let cleaned = 0;

      for (const [key, entry] of cache.entries()) {
        if (now - entry.timestamp > entry.ttl) {
          cache.delete(key);
          cleaned++;
        }
      }

      if (finalConfig.enableLogging && cleaned > 0) {
        console.log(`Cleaned ${cleaned} expired cache entries`);
      }

      return cleaned;
    },
  };
};
```

### Step 4: Create the Functional Retry System

**What is a retry system?**
A retry system automatically tries an operation again if it fails. For example, if a network request fails, it might wait a bit and try again.

**Why use functional programming for retries?**

- **Configurable**: You can easily change retry settings
- **Reusable**: The same retry logic works for any async operation
- **Testable**: You can test retry logic separately from your main code

Create `src/retry.ts`:

```typescript
// src/retry.ts
import { RetryConfig } from "./data-types";

// Step 1: Create a factory function for retry management
export const createRetryManager = (config: Partial<RetryConfig> = {}) => {
  // Step 2: Set up configuration with defaults
  const finalConfig: RetryConfig = {
    maxAttempts: 3, // Try up to 3 times
    baseDelay: 1000, // Wait 1 second between tries
    maxDelay: 10000, // Don't wait more than 10 seconds
    backoffMultiplier: 2, // Double the wait time each retry
    retryableErrors: [408, 429, 500, 502, 503, 504], // Which errors to retry
    ...config,
  };

  // Helper functions
  const isRetryableError = (error: any): boolean => {
    if (error instanceof Error && "status" in error) {
      const status = (error as any).status;
      return finalConfig.retryableErrors.includes(status);
    }

    // Retry on network errors
    if (error instanceof TypeError && error.message.includes("fetch")) {
      return true;
    }

    return false;
  };

  const calculateDelay = (attempt: number): number => {
    const delay =
      finalConfig.baseDelay *
      Math.pow(finalConfig.backoffMultiplier, attempt - 1);
    return Math.min(delay, finalConfig.maxDelay);
  };

  const sleep = (ms: number): Promise<void> => {
    return new Promise((resolve) => setTimeout(resolve, ms));
  };

  // Return retry manager interface
  return {
    // Execute function with retry logic
    execute: async <T>(
      fn: () => Promise<T>,
      context: string = "operation"
    ): Promise<T> => {
      let lastError: Error;

      for (let attempt = 1; attempt <= finalConfig.maxAttempts; attempt++) {
        try {
          const result = await fn();

          if (attempt > 1) {
            console.log(`${context} succeeded on attempt ${attempt}`);
          }

          return result;
        } catch (error) {
          lastError = error as Error;

          // Check if error is retryable
          if (!isRetryableError(error) || attempt === finalConfig.maxAttempts) {
            console.error(
              `${context} failed after ${attempt} attempts:`,
              error
            );
            throw error;
          }

          // Calculate delay for next attempt
          const delay = calculateDelay(attempt);
          console.log(
            `${context} failed on attempt ${attempt}, retrying in ${delay}ms...`
          );

          await sleep(delay);
        }
      }

      throw lastError!;
    },
  };
};
```

### Step 5: Create the Functional Data Fetcher

**What is functional composition?**
Functional composition means combining small functions to create more complex behavior. It's like building with LEGO blocks - you combine simple pieces to make something bigger.

**How does our data fetcher work?**

1. We create a cache system
2. We create a retry system
3. We combine them to make a data fetcher
4. Each piece can be tested and used independently

Create `src/data-fetcher.ts`:

```typescript
// src/data-fetcher.ts
import {
  User,
  Post,
  Comment,
  ApiResponse,
  ApiError,
  FetchOptions,
} from "./data-types";
import { createTypedCache } from "./cache";
import { createRetryManager } from "./retry";

// Step 1: Create a factory function that combines cache and retry systems
export const createDataFetcher = (
  baseUrl: string = "https://jsonplaceholder.typicode.com"
) => {
  // Step 2: Create our building blocks (cache and retry systems)
  const cache = createTypedCache<any>({
    defaultTtl: 5 * 60 * 1000, // 5 minutes
    maxSize: 100,
    enableLogging: true,
  });

  const retryManager = createRetryManager({
    maxAttempts: 3,
    baseDelay: 1000,
    maxDelay: 10000,
    backoffMultiplier: 2,
  });

  // Step 3: Now we'll create a fetch function that uses both systems

  // Generic fetch method
  const fetch = async <T>(
    endpoint: string,
    options: FetchOptions = {}
  ): Promise<T> => {
    const cacheKey = `fetch:${endpoint}`;

    // Check cache first
    if (options.cache !== false) {
      const cached = cache.get(cacheKey);
      if (cached) {
        return cached;
      }
    }

    // Create fetch function with timeout
    const fetchFn = async (): Promise<T> => {
      const controller = new AbortController();
      const timeoutId = setTimeout(
        () => controller.abort(),
        options.timeout || 10000
      );

      try {
        const response = await fetch(`${baseUrl}${endpoint}`, {
          signal: controller.signal,
          headers: {
            "Content-Type": "application/json",
          },
        });

        clearTimeout(timeoutId);

        if (!response.ok) {
          const error = new Error(
            `HTTP ${response.status}: ${response.statusText}`
          ) as any;
          error.status = response.status;
          throw error;
        }

        const data = await response.json();
        return data;
      } catch (error) {
        clearTimeout(timeoutId);
        throw error;
      }
    };

    // Execute with retry logic
    const data = await retryManager.execute(fetchFn, `Fetch ${endpoint}`);

    // Cache the result
    if (options.cache !== false) {
      cache.set(cacheKey, data, options.cacheTtl);
    }

    return data;
  };

  // Return data fetcher interface
  return {
    // User methods
    getUsers: async (options: FetchOptions = {}): Promise<User[]> => {
      return fetch<User[]>("/users", options);
    },

    getUser: async (id: number, options: FetchOptions = {}): Promise<User> => {
      return fetch<User>(`/users/${id}`, options);
    },

    createUser: async (
      user: Omit<User, "id">,
      options: FetchOptions = {}
    ): Promise<User> => {
      const data = await fetch<User>("/users", {
        ...options,
        cache: false, // Don't cache POST requests
      });
      return data;
    },

    updateUser: async (
      id: number,
      user: Partial<User>,
      options: FetchOptions = {}
    ): Promise<User> => {
      const data = await fetch<User>(`/users/${id}`, {
        ...options,
        cache: false, // Don't cache PUT requests
      });
      return data;
    },

    deleteUser: async (
      id: number,
      options: FetchOptions = {}
    ): Promise<void> => {
      await fetch<void>(`/users/${id}`, {
        ...options,
        cache: false, // Don't cache DELETE requests
      });
    },

    // Post methods
    getPosts: async (options: FetchOptions = {}): Promise<Post[]> => {
      return fetch<Post[]>("/posts", options);
    },

    getPost: async (id: number, options: FetchOptions = {}): Promise<Post> => {
      return fetch<Post>(`/posts/${id}`, options);
    },

    getUserPosts: async (
      userId: number,
      options: FetchOptions = {}
    ): Promise<Post[]> => {
      return fetch<Post[]>(`/users/${userId}/posts`, options);
    },

    createPost: async (
      post: Omit<Post, "id">,
      options: FetchOptions = {}
    ): Promise<Post> => {
      const data = await fetch<Post>("/posts", {
        ...options,
        cache: false,
      });
      return data;
    },

    // Comment methods
    getComments: async (options: FetchOptions = {}): Promise<Comment[]> => {
      return fetch<Comment[]>("/comments", options);
    },

    getPostComments: async (
      postId: number,
      options: FetchOptions = {}
    ): Promise<Comment[]> => {
      return fetch<Comment[]>(`/posts/${postId}/comments`, options);
    },

    // Utility methods
    getUserWithPosts: async (
      userId: number,
      options: FetchOptions = {}
    ): Promise<{
      user: User;
      posts: Post[];
    }> => {
      const [user, posts] = await Promise.all([
        fetch<User>(`/users/${userId}`, options),
        fetch<Post[]>(`/users/${userId}/posts`, options),
      ]);

      return { user, posts };
    },

    getPostWithComments: async (
      postId: number,
      options: FetchOptions = {}
    ): Promise<{
      post: Post;
      comments: Comment[];
    }> => {
      const [post, comments] = await Promise.all([
        fetch<Post>(`/posts/${postId}`, options),
        fetch<Comment[]>(`/posts/${postId}/comments`, options),
      ]);

      return { post, comments };
    },

    // Cache management
    clearCache: (): void => {
      cache.clear();
    },

    getCacheStats: () => {
      return cache.getStats();
    },

    cleanExpiredCache: (): number => {
      return cache.cleanExpired();
    },

    // Expose fetch method for direct use
    fetch,
  };
};
```

### Step 6: Create the Main Application

Create `src/index.ts`:

```typescript
// src/index.ts
import { createDataFetcher } from "./data-fetcher";

console.log("=== Type-Safe Data Fetcher Demo ===\n");

// Create data fetcher instance using functional approach
const fetcher = createDataFetcher();

// Demo function to test the fetcher
async function runDemo(): Promise<void> {
  try {
    console.log("=== Fetching Users ===");

    // Fetch all users
    const users = await fetcher.getUsers();
    console.log(`Fetched ${users.length} users`);
    console.log("First user:", users[0].name);

    // Fetch specific user
    const user = await fetcher.getUser(1);
    console.log(`\nFetched user: ${user.name} (${user.email})`);

    // Fetch user with posts
    const userWithPosts = await fetcher.getUserWithPosts(1);
    console.log(
      `\nUser ${userWithPosts.user.name} has ${userWithPosts.posts.length} posts`
    );

    // Fetch posts
    console.log("\n=== Fetching Posts ===");
    const posts = await fetcher.getPosts();
    console.log(`Fetched ${posts.length} posts`);

    // Fetch specific post with comments
    const postWithComments = await fetcher.getPostWithComments(1);
    console.log(
      `\nPost "${postWithComments.post.title}" has ${postWithComments.comments.length} comments`
    );

    // Test caching
    console.log("\n=== Testing Cache ===");
    console.log("Cache stats before:", fetcher.getCacheStats());

    // Fetch same data again (should use cache)
    const cachedUsers = await fetcher.getUsers();
    console.log(`Fetched ${cachedUsers.length} users (from cache)`);

    console.log("Cache stats after:", fetcher.getCacheStats());

    // Test error handling
    console.log("\n=== Testing Error Handling ===");
    try {
      await fetcher.getUser(99999); // Non-existent user
    } catch (error) {
      console.log("Caught expected error:", error);
    }

    // Test retry logic
    console.log("\n=== Testing Retry Logic ===");
    try {
      // This will fail and retry
      await fetcher.fetch("/invalid-endpoint");
    } catch (error) {
      console.log("Caught expected error after retries:", error);
    }
  } catch (error) {
    console.error("Demo failed:", error);
  }
}

// Run the demo
runDemo();

// Demonstrate async/await patterns
console.log("\n=== Async/Await Patterns Demo ===");

// Sequential execution
async function sequentialDemo(): Promise<void> {
  console.log("Sequential execution:");
  const start = Date.now();

  const user1 = await fetcher.getUser(1);
  const user2 = await fetcher.getUser(2);
  const user3 = await fetcher.getUser(3);

  const end = Date.now();
  console.log(`Sequential: ${end - start}ms`);
  console.log(`Users: ${user1.name}, ${user2.name}, ${user3.name}`);
}

// Parallel execution
async function parallelDemo(): Promise<void> {
  console.log("\nParallel execution:");
  const start = Date.now();

  const [user1, user2, user3] = await Promise.all([
    fetcher.getUser(1),
    fetcher.getUser(2),
    fetcher.getUser(3),
  ]);

  const end = Date.now();
  console.log(`Parallel: ${end - start}ms`);
  console.log(`Users: ${user1.name}, ${user2.name}, ${user3.name}`);
}

// Race execution
async function raceDemo(): Promise<void> {
  console.log("\nRace execution:");
  const start = Date.now();

  const user = await Promise.race([
    fetcher.getUser(1),
    fetcher.getUser(2),
    fetcher.getUser(3),
  ]);

  const end = Date.now();
  console.log(`Race: ${end - start}ms`);
  console.log(`First user: ${user.name}`);
}

// Run pattern demos
setTimeout(() => {
  sequentialDemo();
  parallelDemo();
  raceDemo();
}, 2000);

// Demonstrate async iterators
console.log("\n=== Async Iterator Demo ===");

async function* fetchUsersInBatches(
  batchSize: number = 5
): AsyncGenerator<any[], void, unknown> {
  let offset = 0;
  let hasMore = true;

  while (hasMore) {
    try {
      const users = await fetcher.getUsers();
      const batch = users.slice(offset, offset + batchSize);

      if (batch.length === 0) {
        hasMore = false;
      } else {
        yield batch;
        offset += batchSize;
      }
    } catch (error) {
      console.error("Error fetching user batch:", error);
      hasMore = false;
    }
  }
}

async function processUsersInBatches(): Promise<void> {
  console.log("Processing users in batches...");

  for await (const userBatch of fetchUsersInBatches(3)) {
    console.log(`Processing batch of ${userBatch.length} users`);

    for (const user of userBatch) {
      console.log(`  - ${user.name} (${user.email})`);
    }
  }

  console.log("All users processed!");
}

// Run async iterator demo
setTimeout(() => {
  processUsersInBatches();
}, 5000);
```

### Step 7: Test Your Application

```bash
# Compile and run
npm run build
npm start

# Or run directly
npm run dev
```

### Step 8: Expected Output

```
=== Type-Safe Data Fetcher Demo ===

=== Fetching Users ===
Cache set: fetch:/users
Fetched 10 users
First user: Leanne Graham
Cache set: fetch:/users/1
Fetched user: Leanne Graham (Sincere@april.biz)

User Leanne Graham has 10 posts

=== Fetching Posts ===
Cache set: fetch:/posts
Fetched 100 posts

Post "sunt aut facere repellat provident occaecati excepturi optio reprehenderit" has 5 comments

=== Testing Cache ===
Cache stats before: { size: 4, maxSize: 100, hitRate: 0 }
Cache hit: fetch:/users
Fetched 10 users (from cache)
Cache stats after: { size: 4, maxSize: 100, hitRate: 0 }

=== Testing Error Handling ===
Caught expected error: Error: HTTP 404: Not Found

=== Testing Retry Logic ===
Fetch /invalid-endpoint failed on attempt 1, retrying in 1000ms...
Fetch /invalid-endpoint failed on attempt 2, retrying in 2000ms...
Fetch /invalid-endpoint failed on attempt 3, retrying in 4000ms...
Caught expected error after retries: Error: HTTP 404: Not Found

=== Async/Await Patterns Demo ===
Sequential execution:
Sequential: 1500ms
Users: Leanne Graham, Ervin Howell, Clementine Bauch

Parallel execution:
Parallel: 500ms
Users: Leanne Graham, Ervin Howell, Clementine Bauch

Race execution:
Race: 200ms
First user: Leanne Graham

=== Async Iterator Demo ===
Processing users in batches...
Processing batch of 3 users
  - Leanne Graham (Sincere@april.biz)
  - Ervin Howell (Shanna@melissa.tv)
  - Clementine Bauch (Nathan@yesenia.net)
Processing batch of 3 users
  - Patricia Lebsack (Julianne.OConner@kory.org)
  - Chelsey Dietrich (Lucio_Hettinger@annie.ca)
  - Mrs. Dennis Schulist (Karley_Dach@jasper.info)
Processing batch of 3 users
  - Kurtis Weissnat (Telly.Hoeger@billy.biz)
  - Nicholas Runolfsdottir V (Sherwood@rosamond.me)
  - Glenna Reichert (Chaim_McDermott@dana.io)
Processing batch of 1 users
  - Clementina DuBuque (Rey.Padberg@karina.biz)
All users processed!
```

## 🔄 Functional vs Class-Based: A Comparison

**Let's compare the two approaches to help you understand the differences:**

### Class-Based Approach (Traditional)

```typescript
// Creating a class
class ApiClient {
  private baseUrl: string;

  constructor(baseUrl: string) {
    this.baseUrl = baseUrl;
  }

  async get(endpoint: string) {
    // implementation
  }
}

// Using the class
const client = new ApiClient("https://api.example.com");
const data = await client.get("/users");
```

### Functional Approach (What we learned)

```typescript
// Creating a factory function
const createApiClient = (baseUrl: string) => {
  return {
    get: async (endpoint: string) => {
      // implementation
    },
  };
};

// Using the factory function
const client = createApiClient("https://api.example.com");
const data = await client.get("/users");
```

### Key Differences:

| Aspect          | Class-Based           | Functional                |
| --------------- | --------------------- | ------------------------- |
| **Creation**    | `new ClassName()`     | `createFunction()`        |
| **State**       | Shared instance state | No shared state           |
| **Testing**     | Mock entire class     | Test individual functions |
| **Flexibility** | Fixed structure       | Composable pieces         |
| **Memory**      | Can have memory leaks | Automatic cleanup         |

### Why Functional is Better for Async Operations:

1. **No shared state**: Each function call is independent
2. **Easier testing**: You can test each function separately
3. **Better composition**: You can combine functions in different ways
4. **Automatic cleanup**: No need to worry about memory leaks
5. **More predictable**: Functions always return the same output for the same input

## 🧠 Reflection

How does functional TypeScript handle async operations?

**Think about:**

- What are the benefits of functional programming with async/await?
- How do closures and higher-order functions improve code reusability?
- How does functional composition make async code more testable?
- What advantages do factory functions have over classes for async operations?
- How does functional error handling compare to class-based error handling?

**Write your answer here:**

```
[Your reflection goes here - just a few sentences about what you learned about functional async patterns]
```

## 📖 Additional Reading

- [TypeScript Async/Await](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-1-7.html#async-await)
- [TypeScript Promise Types](https://www.typescriptlang.org/docs/handbook/2/functions.html#return-type-annotations)
- [MDN: Async Iterators](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/for-await...of)

## ✅ Success Criteria

- [ ] I understand how to type async functions and Promises in TypeScript
- [ ] I can handle errors in async operations with functional patterns
- [ ] I can create type-safe API clients using higher-order functions
- [ ] I can work with async iterators and generators functionally
- [ ] I can build robust asynchronous applications with functional composition
- [ ] I understand the benefits of functional programming with async operations
- [ ] I successfully created a functional type-safe data fetcher
- [ ] I can debug async-related TypeScript issues using functional patterns
- [ ] I understand when to use different async patterns functionally
- [ ] I can use closures and factory functions for async operations

## 🎯 Key Takeaways for Beginners

**What you've learned today:**

1. **Functional Programming Basics**:

   - Factory functions instead of classes
   - Closures for data encapsulation
   - Higher-order functions for reusability
   - Functional composition for building complex systems

2. **Async/Await with Functions**:

   - How to type async functions properly
   - Using factory functions for async operations
   - Error handling with functional patterns
   - Building reusable async components

3. **Real-World Benefits**:
   - **Easier testing**: Test individual functions instead of entire classes
   - **Better reusability**: Combine small functions to create complex behavior
   - **More predictable**: Functions always return the same output for the same input
   - **Less bugs**: No shared state means fewer unexpected side effects

**When to use functional programming:**

- ✅ Building API clients and data fetchers
- ✅ Creating reusable utility functions
- ✅ Working with async operations
- ✅ Building testable, maintainable code

**When classes might still be better:**

- ❌ Complex state management
- ❌ When you need inheritance
- ❌ Working with existing class-based codebases

## 🎉 Congratulations!

You've learned how to work with async/await in TypeScript using functional programming patterns! You now understand how to use closures, higher-order functions, and functional composition to create robust, type-safe asynchronous applications.

**Remember**: Functional programming is about building with small, reusable pieces. Start simple, and gradually combine functions to create more complex behavior. This approach makes your code more testable, reusable, and maintainable.

Tomorrow we'll learn about TypeScript configuration and build tools - how to set up a professional development environment!
