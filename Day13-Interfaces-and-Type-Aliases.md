# Day 13 — Interfaces & Type Aliases

## 🎯 What You'll Learn Today

- What interfaces are and how to create them
- How to define object shapes with interfaces
- What type aliases are and when to use them
- How interfaces and type aliases differ
- How to extend and combine interfaces

## 📚 The Big Picture

Yesterday you learned about basic types. Today you'll learn about interfaces and type aliases - powerful tools for defining the shape of your data. Think of interfaces like blueprints for objects: they describe what properties an object should have and what types those properties should be.

## 🔍 Step-by-Step Learning

### What Are Interfaces?

Interfaces define the structure of objects. They describe what properties an object should have and what types those properties should be.

**Real-world analogy:** A job description

- A job description lists what skills and qualifications a person should have
- An interface lists what properties and methods an object should have
- Both serve as contracts that define expectations

## 🏗️ Creating Interfaces

### Basic Interface

```typescript
interface Person {
  name: string;
  age: number;
  email: string;
}

// Create an object that follows the Person interface
const person: Person = {
  name: "Alice Johnson",
  age: 28,
  email: "alice@example.com",
};

// TypeScript will check that the object matches the interface
console.log(person.name); // "Alice Johnson"
```

### Interface with Optional Properties

```typescript
interface User {
  id: number;
  name: string;
  email: string;
  age?: number; // Optional property
  phone?: string; // Optional property
  isActive?: boolean; // Optional property
}

// All of these are valid
const user1: User = {
  id: 1,
  name: "Alice",
  email: "alice@example.com",
};

const user2: User = {
  id: 2,
  name: "Bob",
  email: "bob@example.com",
  age: 25,
  phone: "123-456-7890",
  isActive: true,
};
```

### Interface with Readonly Properties

```typescript
interface Config {
  readonly apiUrl: string;
  readonly version: string;
  timeout: number;
}

const config: Config = {
  apiUrl: "https://api.example.com",
  version: "1.0.0",
  timeout: 5000,
};

// This is allowed
config.timeout = 10000;

// This would cause an error
// config.apiUrl = "https://new-api.com"; // Error: Cannot assign to 'apiUrl' because it is a read-only property
```

### Interface with Methods

```typescript
interface Calculator {
  add(a: number, b: number): number;
  subtract(a: number, b: number): number;
  multiply(a: number, b: number): number;
  divide(a: number, b: number): number;
}

const calculator: Calculator = {
  add: (a, b) => a + b,
  subtract: (a, b) => a - b,
  multiply: (a, b) => a * b,
  divide: (a, b) => (b !== 0 ? a / b : 0),
};

console.log(calculator.add(5, 3)); // 8
console.log(calculator.multiply(4, 7)); // 28
```

## 🔄 Extending Interfaces

### Basic Extension

```typescript
interface Animal {
  name: string;
  age: number;
}

interface Dog extends Animal {
  breed: string;
  isGoodBoy: boolean;
}

interface Cat extends Animal {
  color: string;
  isIndoor: boolean;
}

const dog: Dog = {
  name: "Buddy",
  age: 3,
  breed: "Golden Retriever",
  isGoodBoy: true,
};

const cat: Cat = {
  name: "Whiskers",
  age: 2,
  color: "Orange",
  isIndoor: true,
};
```

### Multiple Interface Extension

```typescript
interface Flyable {
  fly(): void;
}

interface Swimmable {
  swim(): void;
}

interface Duck extends Animal, Flyable, Swimmable {
  quack(): void;
}

const duck: Duck = {
  name: "Donald",
  age: 1,
  fly: () => console.log("Flying high!"),
  swim: () => console.log("Swimming in the pond"),
  quack: () => console.log("Quack quack!"),
};
```

## 🏷️ Type Aliases

Type aliases create new names for existing types. They're similar to interfaces but more flexible.

### Basic Type Aliases

```typescript
// Simple type alias
type ID = string | number;
type Status = "pending" | "approved" | "rejected";

// Using type aliases
const userId: ID = "user-123";
const requestStatus: Status = "pending";

// Type alias for function
type MathOperation = (a: number, b: number) => number;

const add: MathOperation = (a, b) => a + b;
const multiply: MathOperation = (a, b) => a * b;
```

### Complex Type Aliases

```typescript
// Type alias for object
type Point = {
  x: number;
  y: number;
};

type Circle = {
  center: Point;
  radius: number;
};

const circle: Circle = {
  center: { x: 10, y: 20 },
  radius: 5,
};

// Type alias for union types
type StringOrNumber = string | number;
type Theme = "light" | "dark" | "auto";
```

## 🆚 Interfaces vs Type Aliases

### When to Use Interfaces

```typescript
// Use interfaces for object shapes that might be extended
interface Vehicle {
  brand: string;
  model: string;
  year: number;
}

interface Car extends Vehicle {
  doors: number;
  fuelType: string;
}

interface Motorcycle extends Vehicle {
  hasWindshield: boolean;
  engineSize: number;
}
```

### When to Use Type Aliases

```typescript
// Use type aliases for unions, primitives, and complex types
type Status = "loading" | "success" | "error";
type ID = string | number;
type EventHandler = (event: Event) => void;

// Type aliases can represent any type
type StringArray = string[];
type NumberOrString = number | string;
type Callback = () => void;
```

## 🔧 Advanced Interface Features

### Index Signatures

```typescript
interface StringDictionary {
  [key: string]: string;
}

interface NumberDictionary {
  [key: string]: number;
}

const colors: StringDictionary = {
  red: "#FF0000",
  green: "#00FF00",
  blue: "#0000FF",
};

const scores: NumberDictionary = {
  math: 95,
  science: 87,
  english: 92,
};
```

### Function Interfaces

```typescript
interface SearchFunction {
  (source: string, subString: string): boolean;
}

const mySearch: SearchFunction = function (source, subString) {
  return source.indexOf(subString) > -1;
};

// Arrow function version
const mySearchArrow: SearchFunction = (source, subString) => {
  return source.includes(subString);
};
```

## 💻 Task: User Management System

Create a `User` interface with typed fields and build a user management system.

### Step 1: Understanding the Task

We want to:

1. Create interfaces for different types of users
2. Build a user management system using these interfaces
3. Demonstrate interface extension and composition
4. Show how interfaces help with type safety

### Step 2: Create the Interfaces

Create `src/user-interfaces.ts`:

```typescript
// src/user-interfaces.ts

// Base user interface
interface BaseUser {
  id: number;
  name: string;
  email: string;
  createdAt: Date;
  isActive: boolean;
}

// User roles
type UserRole = "admin" | "moderator" | "user" | "guest";

// User status
type UserStatus = "online" | "offline" | "away" | "busy";

// Extended user interface
interface User extends BaseUser {
  role: UserRole;
  status: UserStatus;
  lastLogin?: Date;
  profile?: UserProfile;
}

// User profile interface
interface UserProfile {
  avatar?: string;
  bio?: string;
  location?: string;
  website?: string;
  socialLinks?: SocialLinks;
}

// Social links interface
interface SocialLinks {
  twitter?: string;
  linkedin?: string;
  github?: string;
}

// Admin user interface (extends User)
interface AdminUser extends User {
  role: "admin";
  permissions: Permission[];
  canManageUsers: boolean;
  canModerateContent: boolean;
}

// Permission type
type Permission = "read" | "write" | "delete" | "moderate" | "admin";

// User preferences interface
interface UserPreferences {
  theme: "light" | "dark" | "auto";
  language: string;
  notifications: NotificationSettings;
  privacy: PrivacySettings;
}

// Notification settings
interface NotificationSettings {
  email: boolean;
  push: boolean;
  sms: boolean;
  marketing: boolean;
}

// Privacy settings
interface PrivacySettings {
  profileVisibility: "public" | "friends" | "private";
  showEmail: boolean;
  showLastSeen: boolean;
  allowDirectMessages: boolean;
}

// User activity interface
interface UserActivity {
  userId: number;
  action: string;
  timestamp: Date;
  details?: Record<string, any>;
}

// User statistics interface
interface UserStats {
  userId: number;
  totalPosts: number;
  totalComments: number;
  totalLikes: number;
  joinDate: Date;
  lastActivity: Date;
}
```

### Step 3: Create the User Management System

Create `src/user-manager.ts`:

```typescript
// src/user-manager.ts
import {
  User,
  AdminUser,
  UserProfile,
  UserPreferences,
  UserActivity,
  UserStats,
  UserRole,
  UserStatus,
} from "./user-interfaces";

class UserManager {
  private users: User[] = [];
  private activities: UserActivity[] = [];
  private stats: Map<number, UserStats> = new Map();

  // Create a new user
  createUser(userData: Omit<User, "id" | "createdAt">): User {
    const newUser: User = {
      ...userData,
      id: this.generateId(),
      createdAt: new Date(),
    };

    this.users.push(newUser);
    this.initializeUserStats(newUser.id);
    this.logActivity(newUser.id, "user_created", { name: newUser.name });

    return newUser;
  }

  // Create an admin user
  createAdminUser(
    userData: Omit<AdminUser, "id" | "createdAt" | "role">
  ): AdminUser {
    const newAdmin: AdminUser = {
      ...userData,
      id: this.generateId(),
      createdAt: new Date(),
      role: "admin",
      permissions: ["read", "write", "delete", "moderate", "admin"],
      canManageUsers: true,
      canModerateContent: true,
    };

    this.users.push(newAdmin);
    this.initializeUserStats(newAdmin.id);
    this.logActivity(newAdmin.id, "admin_created", { name: newAdmin.name });

    return newAdmin;
  }

  // Get user by ID
  getUserById(id: number): User | undefined {
    return this.users.find((user) => user.id === id);
  }

  // Get all users
  getAllUsers(): User[] {
    return [...this.users];
  }

  // Get users by role
  getUsersByRole(role: UserRole): User[] {
    return this.users.filter((user) => user.role === role);
  }

  // Update user profile
  updateUserProfile(userId: number, profile: UserProfile): boolean {
    const user = this.getUserById(userId);
    if (user) {
      user.profile = { ...user.profile, ...profile };
      this.logActivity(userId, "profile_updated", { profile });
      return true;
    }
    return false;
  }

  // Update user status
  updateUserStatus(userId: number, status: UserStatus): boolean {
    const user = this.getUserById(userId);
    if (user) {
      user.status = status;
      user.lastLogin = new Date();
      this.logActivity(userId, "status_updated", { status });
      return true;
    }
    return false;
  }

  // Delete user
  deleteUser(userId: number): boolean {
    const userIndex = this.users.findIndex((user) => user.id === userId);
    if (userIndex !== -1) {
      this.users.splice(userIndex, 1);
      this.stats.delete(userId);
      this.logActivity(userId, "user_deleted", {});
      return true;
    }
    return false;
  }

  // Get user statistics
  getUserStats(userId: number): UserStats | undefined {
    return this.stats.get(userId);
  }

  // Get user activities
  getUserActivities(userId: number): UserActivity[] {
    return this.activities.filter((activity) => activity.userId === userId);
  }

  // Private helper methods
  private generateId(): number {
    return Math.max(0, ...this.users.map((u) => u.id)) + 1;
  }

  private initializeUserStats(userId: number): void {
    this.stats.set(userId, {
      userId,
      totalPosts: 0,
      totalComments: 0,
      totalLikes: 0,
      joinDate: new Date(),
      lastActivity: new Date(),
    });
  }

  private logActivity(
    userId: number,
    action: string,
    details?: Record<string, any>
  ): void {
    this.activities.push({
      userId,
      action,
      timestamp: new Date(),
      details,
    });
  }
}
```

### Step 4: Create the Main Application

Create `src/index.ts`:

```typescript
// src/index.ts
import { UserManager } from "./user-manager";
import { UserPreferences } from "./user-interfaces";

// Create user manager instance
const userManager = new UserManager();

console.log("=== User Management System Demo ===\n");

// Create regular users
const user1 = userManager.createUser({
  name: "Alice Johnson",
  email: "alice@example.com",
  role: "user",
  status: "online",
  isActive: true,
});

const user2 = userManager.createUser({
  name: "Bob Smith",
  email: "bob@example.com",
  role: "moderator",
  status: "away",
  isActive: true,
  profile: {
    avatar: "https://example.com/avatar2.jpg",
    bio: "Software developer and tech enthusiast",
    location: "San Francisco, CA",
    socialLinks: {
      github: "https://github.com/bobsmith",
      linkedin: "https://linkedin.com/in/bobsmith",
    },
  },
});

// Create admin user
const admin = userManager.createAdminUser({
  name: "Charlie Admin",
  email: "charlie@example.com",
  status: "online",
  isActive: true,
  profile: {
    avatar: "https://example.com/admin-avatar.jpg",
    bio: "System administrator",
    location: "New York, NY",
  },
});

console.log("Created users:");
console.log("User 1:", user1.name, `(${user1.role})`);
console.log("User 2:", user2.name, `(${user2.role})`);
console.log("Admin:", admin.name, `(${admin.role})`);

// Update user profiles
userManager.updateUserProfile(user1.id, {
  avatar: "https://example.com/avatar1.jpg",
  bio: "Frontend developer passionate about React and TypeScript",
  location: "Seattle, WA",
  website: "https://alicejohnson.dev",
  socialLinks: {
    twitter: "https://twitter.com/alicejohnson",
    github: "https://github.com/alicejohnson",
  },
});

// Update user status
userManager.updateUserStatus(user1.id, "busy");
userManager.updateUserStatus(user2.id, "online");

console.log("\n=== User Information ===");
const allUsers = userManager.getAllUsers();
allUsers.forEach((user) => {
  console.log(`\n${user.name} (${user.role}):`);
  console.log(`  Email: ${user.email}`);
  console.log(`  Status: ${user.status}`);
  console.log(`  Active: ${user.isActive}`);
  if (user.profile) {
    console.log(`  Bio: ${user.profile.bio || "No bio"}`);
    console.log(`  Location: ${user.profile.location || "Not specified"}`);
  }
  if (user.role === "admin") {
    const adminUser = user as any; // Type assertion for demo
    console.log(`  Can manage users: ${adminUser.canManageUsers}`);
    console.log(`  Can moderate content: ${adminUser.canModerateContent}`);
  }
});

// Get users by role
console.log("\n=== Users by Role ===");
const moderators = userManager.getUsersByRole("moderator");
console.log(
  "Moderators:",
  moderators.map((u) => u.name)
);

const admins = userManager.getUsersByRole("admin");
console.log(
  "Admins:",
  admins.map((u) => u.name)
);

// Get user statistics
console.log("\n=== User Statistics ===");
allUsers.forEach((user) => {
  const stats = userManager.getUserStats(user.id);
  if (stats) {
    console.log(`${user.name}: Joined ${stats.joinDate.toDateString()}`);
  }
});

// Get user activities
console.log("\n=== Recent Activities ===");
allUsers.forEach((user) => {
  const activities = userManager.getUserActivities(user.id);
  console.log(
    `${user.name} activities:`,
    activities.map((a) => a.action).join(", ")
  );
});

// Demonstrate type safety
console.log("\n=== Type Safety Demo ===");

// This works - correct types
const validUser: User = {
  id: 999,
  name: "Test User",
  email: "test@example.com",
  role: "user",
  status: "offline",
  isActive: true,
  createdAt: new Date(),
};

// These would cause TypeScript errors (uncomment to see):
// const invalidUser: User = {
//   id: "not-a-number", // Error: Type 'string' is not assignable to type 'number'
//   name: 123, // Error: Type 'number' is not assignable to type 'string'
//   role: "superuser" // Error: Type '"superuser"' is not assignable to type 'UserRole'
// };

console.log("Type safety ensures data integrity!");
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
=== User Management System Demo ===

Created users:
User 1: Alice Johnson (user)
User 2: Bob Smith (moderator)
Admin: Charlie Admin (admin)

=== User Information ===

Alice Johnson (user):
  Email: alice@example.com
  Status: busy
  Active: true
  Bio: Frontend developer passionate about React and TypeScript
  Location: Seattle, WA

Bob Smith (moderator):
  Email: bob@example.com
  Status: online
  Active: true
  Bio: Software developer and tech enthusiast
  Location: San Francisco, CA

Charlie Admin (admin):
  Email: charlie@example.com
  Status: online
  Active: true
  Bio: System administrator
  Location: New York, NY
  Can manage users: true
  Can moderate content: true

=== Users by Role ===
Moderators: Bob Smith
Admins: Charlie Admin

=== User Statistics ===
Alice Johnson: Joined [current date]
Bob Smith: Joined [current date]
Charlie Admin: Joined [current date]

=== Recent Activities ===
Alice Johnson activities: user_created, profile_updated, status_updated
Bob Smith activities: user_created, status_updated
Charlie Admin activities: admin_created

=== Type Safety Demo ===
Type safety ensures data integrity!
```

### Step 7: Bonus Challenges

1. Add more user roles and permissions
2. Create a user authentication system
3. Add user preferences and settings
4. Implement user search and filtering
5. Add user activity tracking and analytics
6. Create a user dashboard interface

## 🧠 Reflection

How do interfaces differ from type aliases?

**Think about:**

- When would you choose an interface over a type alias?
- How do interfaces help with code organization and reusability?
- What are the benefits of extending interfaces?
- How do interfaces make your code more maintainable?

**Write your answer here:**

```
[Your reflection goes here - just a few sentences about what you learned]
```

## 📖 Additional Reading

- [TypeScript Interfaces](https://www.typescriptlang.org/docs/handbook/2/objects.html)
- [TypeScript Type Aliases](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#type-aliases)
- [TypeScript Interface vs Type Alias](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#differences-between-type-aliases-and-interfaces)

## ✅ Success Criteria

- [ ] I understand what interfaces are and how to create them
- [ ] I can define object shapes with interfaces
- [ ] I understand what type aliases are and when to use them
- [ ] I know the differences between interfaces and type aliases
- [ ] I can extend and combine interfaces
- [ ] I can use optional and readonly properties
- [ ] I successfully created a user management system with interfaces
- [ ] I can debug interface-related errors
- [ ] I understand how interfaces improve code quality

## 🎉 Congratulations!

You've learned how to define the shape of your data with interfaces and type aliases! These tools make your code more structured and type-safe. Tomorrow we'll learn about function typing - how to specify the types of parameters and return values for functions!
