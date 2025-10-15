# Day 16 — Enums & Literal Types

## 🎯 What You'll Learn Today

- What enums are and how to create them
- How to use enums for constant values
- What literal types are and when to use them
- How to combine enums and literal types
- How to create type-safe constants and configurations

## 📚 The Big Picture

Yesterday you completed the TypeScript basics! Today you'll learn about enums and literal types - powerful features for creating type-safe constants and configurations. Think of enums like a menu with predefined options: you can only choose from the available items, which prevents mistakes and makes your code more readable.

## 🔍 Step-by-Step Learning

### What Are Enums?

Enums (enumerations) are a way to define a set of named constants. They help you create a group of related values that are type-safe and easy to use.

**Real-world analogy:** A traffic light

- A traffic light has three states: Red, Yellow, Green
- You can't have a "Purple" traffic light
- Enums work the same way - they limit your options to predefined values

## 🔢 Basic Enums

### Numeric Enums

```typescript
// Basic numeric enum
enum Direction {
  Up, // 0
  Down, // 1
  Left, // 2
  Right, // 3
}

// Using the enum
let playerDirection: Direction = Direction.Up;
console.log(playerDirection); // 0

// You can also access by value
console.log(Direction[0]); // "Up"
console.log(Direction[1]); // "Down"
```

### Custom Numeric Enums

```typescript
// Custom numeric enum with specific values
enum Status {
  Pending = 1,
  Approved = 2,
  Rejected = 3,
  Cancelled = 4,
}

// Using the enum
let requestStatus: Status = Status.Pending;
console.log(requestStatus); // 1

// Check status
if (requestStatus === Status.Approved) {
  console.log("Request approved!");
}
```

### String Enums

```typescript
// String enum
enum Color {
  Red = "red",
  Green = "green",
  Blue = "blue",
  Yellow = "yellow",
}

// Using string enums
let favoriteColor: Color = Color.Blue;
console.log(favoriteColor); // "blue"

// String enums are more readable and don't have reverse mapping
function setBackgroundColor(color: Color): void {
  document.body.style.backgroundColor = color;
}

setBackgroundColor(Color.Red);
```

### Mixed Enums

```typescript
// Mixed enum (not recommended, but possible)
enum MixedEnum {
  No = 0,
  Yes = "yes",
  Maybe = 2,
}

let answer: MixedEnum = MixedEnum.Yes;
console.log(answer); // "yes"
```

## 🎯 Literal Types

Literal types allow you to specify exact values that a variable can have.

### String Literal Types

```typescript
// String literal types
type Theme = "light" | "dark" | "auto";
type Size = "small" | "medium" | "large";
type Status = "loading" | "success" | "error";

// Using literal types
let currentTheme: Theme = "dark";
let buttonSize: Size = "medium";
let apiStatus: Status = "loading";

// Function with literal types
function setTheme(theme: Theme): void {
  console.log(`Setting theme to: ${theme}`);
}

setTheme("light"); // Valid
// setTheme("purple"); // Error: Argument of type '"purple"' is not assignable to parameter of type 'Theme'
```

### Numeric Literal Types

```typescript
// Numeric literal types
type DiceRoll = 1 | 2 | 3 | 4 | 5 | 6;
type HttpStatus = 200 | 201 | 400 | 401 | 404 | 500;

// Using numeric literal types
let diceResult: DiceRoll = 3;
let responseCode: HttpStatus = 200;

// Function with numeric literal types
function handleHttpStatus(status: HttpStatus): string {
  switch (status) {
    case 200:
    case 201:
      return "Success";
    case 400:
    case 401:
      return "Client Error";
    case 404:
      return "Not Found";
    case 500:
      return "Server Error";
    default:
      return "Unknown";
  }
}
```

### Boolean Literal Types

```typescript
// Boolean literal types
type TrueOnly = true;
type FalseOnly = false;

// Using boolean literal types
let isEnabled: TrueOnly = true;
let isDisabled: FalseOnly = false;

// Function that returns specific boolean literal
function isUserAdmin(): true {
  return true; // Must return exactly true
}
```

## 🔗 Combining Enums and Literal Types

### Enum-like Literal Types

```typescript
// Using literal types to create enum-like behavior
const UserRole = {
  Admin: "admin",
  User: "user",
  Guest: "guest",
} as const;

type UserRole = (typeof UserRole)[keyof typeof UserRole];

// Using the literal type
let userRole: UserRole = UserRole.Admin;
console.log(userRole); // "admin"

// Function with the literal type
function checkPermission(role: UserRole): boolean {
  return role === UserRole.Admin;
}
```

### Const Assertions

```typescript
// Using const assertions for literal types
const colors = ["red", "green", "blue"] as const;
type Color = (typeof colors)[number]; // "red" | "green" | "blue"

const config = {
  apiUrl: "https://api.example.com",
  timeout: 5000,
  retries: 3,
} as const;

type Config = typeof config;
// Config is now readonly and has literal types
```

## 🏗️ Advanced Enum Patterns

### Enum with Methods

```typescript
// Enum with methods (using namespace)
enum UserStatus {
  Active = "active",
  Inactive = "inactive",
  Suspended = "suspended",
  Banned = "banned",
}

namespace UserStatus {
  export function isActive(status: UserStatus): boolean {
    return status === UserStatus.Active;
  }

  export function canLogin(status: UserStatus): boolean {
    return status === UserStatus.Active;
  }

  export function getDisplayName(status: UserStatus): string {
    switch (status) {
      case UserStatus.Active:
        return "Active User";
      case UserStatus.Inactive:
        return "Inactive User";
      case UserStatus.Suspended:
        return "Suspended User";
      case UserStatus.Banned:
        return "Banned User";
      default:
        return "Unknown Status";
    }
  }
}

// Using the enum with methods
let status: UserStatus = UserStatus.Active;
console.log(UserStatus.isActive(status)); // true
console.log(UserStatus.getDisplayName(status)); // "Active User"
```

### Enum with Computed Values

```typescript
// Enum with computed values
enum FileSize {
  Small = 1024,
  Medium = Small * 10,
  Large = Medium * 10,
  ExtraLarge = Large * 10,
}

console.log(FileSize.Small); // 1024
console.log(FileSize.Medium); // 10240
console.log(FileSize.Large); // 102400
console.log(FileSize.ExtraLarge); // 1024000
```

## 💻 Task: User Roles and Access Levels

Create an enum for user roles and access levels with a comprehensive permission system.

### Step 1: Understanding the Task

We want to:

1. Create enums for user roles and access levels
2. Build a permission system using these enums
3. Create type-safe functions for role checking
4. Demonstrate the benefits of enums over plain strings

### Step 2: Create the Enum System

Create `src/user-enums.ts`:

```typescript
// src/user-enums.ts

// User roles enum
export enum UserRole {
  SuperAdmin = "super_admin",
  Admin = "admin",
  Moderator = "moderator",
  Editor = "editor",
  Author = "author",
  User = "user",
  Guest = "guest",
}

// Access levels enum
export enum AccessLevel {
  None = 0,
  Read = 1,
  Write = 2,
  Delete = 3,
  Admin = 4,
  SuperAdmin = 5,
}

// Permission types enum
export enum Permission {
  // User management
  CreateUser = "create_user",
  ReadUser = "read_user",
  UpdateUser = "update_user",
  DeleteUser = "delete_user",

  // Content management
  CreateContent = "create_content",
  ReadContent = "read_content",
  UpdateContent = "update_content",
  DeleteContent = "delete_content",
  PublishContent = "publish_content",

  // System management
  ViewLogs = "view_logs",
  ManageSettings = "manage_settings",
  BackupData = "backup_data",
  RestoreData = "restore_data",
}

// User status enum
export enum UserStatus {
  Active = "active",
  Inactive = "inactive",
  Suspended = "suspended",
  Banned = "banned",
  Pending = "pending",
}

// Content status enum
export enum ContentStatus {
  Draft = "draft",
  Review = "review",
  Published = "published",
  Archived = "archived",
  Deleted = "deleted",
}
```

### Step 3: Create the Permission System

Create `src/permission-system.ts`:

```typescript
// src/permission-system.ts
import {
  UserRole,
  AccessLevel,
  Permission,
  UserStatus,
  ContentStatus,
} from "./user-enums";

// Permission mapping for each role
const ROLE_PERMISSIONS: Record<UserRole, Permission[]> = {
  [UserRole.SuperAdmin]: [
    Permission.CreateUser,
    Permission.ReadUser,
    Permission.UpdateUser,
    Permission.DeleteUser,
    Permission.CreateContent,
    Permission.ReadContent,
    Permission.UpdateContent,
    Permission.DeleteContent,
    Permission.PublishContent,
    Permission.ViewLogs,
    Permission.ManageSettings,
    Permission.BackupData,
    Permission.RestoreData,
  ],
  [UserRole.Admin]: [
    Permission.CreateUser,
    Permission.ReadUser,
    Permission.UpdateUser,
    Permission.DeleteUser,
    Permission.CreateContent,
    Permission.ReadContent,
    Permission.UpdateContent,
    Permission.DeleteContent,
    Permission.PublishContent,
    Permission.ViewLogs,
    Permission.ManageSettings,
  ],
  [UserRole.Moderator]: [
    Permission.ReadUser,
    Permission.UpdateUser,
    Permission.CreateContent,
    Permission.ReadContent,
    Permission.UpdateContent,
    Permission.DeleteContent,
    Permission.PublishContent,
  ],
  [UserRole.Editor]: [
    Permission.CreateContent,
    Permission.ReadContent,
    Permission.UpdateContent,
    Permission.PublishContent,
  ],
  [UserRole.Author]: [
    Permission.CreateContent,
    Permission.ReadContent,
    Permission.UpdateContent,
  ],
  [UserRole.User]: [Permission.ReadContent],
  [UserRole.Guest]: [],
};

// Access level mapping for each role
const ROLE_ACCESS_LEVELS: Record<UserRole, AccessLevel> = {
  [UserRole.SuperAdmin]: AccessLevel.SuperAdmin,
  [UserRole.Admin]: AccessLevel.Admin,
  [UserRole.Moderator]: AccessLevel.Delete,
  [UserRole.Editor]: AccessLevel.Write,
  [UserRole.Author]: AccessLevel.Write,
  [UserRole.User]: AccessLevel.Read,
  [UserRole.Guest]: AccessLevel.None,
};

// User interface
export interface User {
  id: number;
  name: string;
  email: string;
  role: UserRole;
  status: UserStatus;
  createdAt: Date;
  lastLogin?: Date;
}

// Content interface
export interface Content {
  id: number;
  title: string;
  content: string;
  authorId: number;
  status: ContentStatus;
  createdAt: Date;
  updatedAt: Date;
  publishedAt?: Date;
}

// Permission system class
export class PermissionSystem {
  // Check if user has specific permission
  static hasPermission(user: User, permission: Permission): boolean {
    // Check if user is active
    if (user.status !== UserStatus.Active) {
      return false;
    }

    // Get user's permissions
    const userPermissions = ROLE_PERMISSIONS[user.role] || [];
    return userPermissions.includes(permission);
  }

  // Check if user has access level
  static hasAccessLevel(user: User, requiredLevel: AccessLevel): boolean {
    if (user.status !== UserStatus.Active) {
      return false;
    }

    const userAccessLevel = ROLE_ACCESS_LEVELS[user.role];
    return userAccessLevel >= requiredLevel;
  }

  // Check if user can perform action on content
  static canPerformAction(
    user: User,
    action: Permission,
    content?: Content
  ): boolean {
    if (!this.hasPermission(user, action)) {
      return false;
    }

    // Additional checks for content-specific actions
    if (content) {
      switch (action) {
        case Permission.UpdateContent:
        case Permission.DeleteContent:
          // Users can only modify their own content unless they're admin+
          if (user.role === UserRole.Author && content.authorId !== user.id) {
            return false;
          }
          break;
        case Permission.PublishContent:
          // Only editors and above can publish
          if (user.role === UserRole.Author) {
            return false;
          }
          break;
      }
    }

    return true;
  }

  // Get all permissions for a role
  static getRolePermissions(role: UserRole): Permission[] {
    return [...(ROLE_PERMISSIONS[role] || [])];
  }

  // Get access level for a role
  static getRoleAccessLevel(role: UserRole): AccessLevel {
    return ROLE_ACCESS_LEVELS[role];
  }

  // Check if user can access content based on status
  static canAccessContent(user: User, content: Content): boolean {
    // Super admins and admins can access all content
    if (user.role === UserRole.SuperAdmin || user.role === UserRole.Admin) {
      return true;
    }

    // Published content is accessible to all active users
    if (content.status === ContentStatus.Published) {
      return user.status === UserStatus.Active;
    }

    // Draft content is only accessible to the author and editors+
    if (content.status === ContentStatus.Draft) {
      if (content.authorId === user.id) {
        return true;
      }
      return (
        user.role === UserRole.Editor ||
        user.role === UserRole.Moderator ||
        user.role === UserRole.Admin ||
        user.role === UserRole.SuperAdmin
      );
    }

    // Review content is accessible to moderators+
    if (content.status === ContentStatus.Review) {
      return (
        user.role === UserRole.Moderator ||
        user.role === UserRole.Admin ||
        user.role === UserRole.SuperAdmin
      );
    }

    return false;
  }

  // Get user's role display name
  static getRoleDisplayName(role: UserRole): string {
    switch (role) {
      case UserRole.SuperAdmin:
        return "Super Administrator";
      case UserRole.Admin:
        return "Administrator";
      case UserRole.Moderator:
        return "Moderator";
      case UserRole.Editor:
        return "Editor";
      case UserRole.Author:
        return "Author";
      case UserRole.User:
        return "User";
      case UserRole.Guest:
        return "Guest";
      default:
        return "Unknown Role";
    }
  }

  // Get status display name
  static getStatusDisplayName(status: UserStatus): string {
    switch (status) {
      case UserStatus.Active:
        return "Active";
      case UserStatus.Inactive:
        return "Inactive";
      case UserStatus.Suspended:
        return "Suspended";
      case UserStatus.Banned:
        return "Banned";
      case UserStatus.Pending:
        return "Pending";
      default:
        return "Unknown Status";
    }
  }
}
```

### Step 4: Create the Main Application

Create `src/index.ts`:

```typescript
// src/index.ts
import {
  UserRole,
  AccessLevel,
  Permission,
  UserStatus,
  ContentStatus,
} from "./user-enums";
import { PermissionSystem, User, Content } from "./permission-system";

console.log("=== User Roles and Access Levels Demo ===\n");

// Create sample users
const users: User[] = [
  {
    id: 1,
    name: "Alice SuperAdmin",
    email: "alice@example.com",
    role: UserRole.SuperAdmin,
    status: UserStatus.Active,
    createdAt: new Date("2024-01-01"),
    lastLogin: new Date(),
  },
  {
    id: 2,
    name: "Bob Admin",
    email: "bob@example.com",
    role: UserRole.Admin,
    status: UserStatus.Active,
    createdAt: new Date("2024-01-02"),
    lastLogin: new Date(),
  },
  {
    id: 3,
    name: "Charlie Author",
    email: "charlie@example.com",
    role: UserRole.Author,
    status: UserStatus.Active,
    createdAt: new Date("2024-01-03"),
    lastLogin: new Date(),
  },
  {
    id: 4,
    name: "Diana User",
    email: "diana@example.com",
    role: UserRole.User,
    status: UserStatus.Active,
    createdAt: new Date("2024-01-04"),
    lastLogin: new Date(),
  },
  {
    id: 5,
    name: "Eve Suspended",
    email: "eve@example.com",
    role: UserRole.Moderator,
    status: UserStatus.Suspended,
    createdAt: new Date("2024-01-05"),
    lastLogin: new Date("2024-01-10"),
  },
];

// Create sample content
const content: Content[] = [
  {
    id: 1,
    title: "Published Article",
    content: "This is a published article...",
    authorId: 3,
    status: ContentStatus.Published,
    createdAt: new Date("2024-01-15"),
    updatedAt: new Date("2024-01-15"),
    publishedAt: new Date("2024-01-15"),
  },
  {
    id: 2,
    title: "Draft Article",
    content: "This is a draft article...",
    authorId: 3,
    status: ContentStatus.Draft,
    createdAt: new Date("2024-01-16"),
    updatedAt: new Date("2024-01-16"),
  },
  {
    id: 3,
    title: "Review Article",
    content: "This is an article under review...",
    authorId: 2,
    status: ContentStatus.Review,
    createdAt: new Date("2024-01-17"),
    updatedAt: new Date("2024-01-17"),
  },
];

// Test permission system
console.log("=== Permission Testing ===");

users.forEach((user) => {
  console.log(
    `\n--- ${user.name} (${PermissionSystem.getRoleDisplayName(user.role)}) ---`
  );
  console.log(`Status: ${PermissionSystem.getStatusDisplayName(user.status)}`);
  console.log(
    `Access Level: ${PermissionSystem.getRoleAccessLevel(user.role)}`
  );

  // Test specific permissions
  const permissionsToTest = [
    Permission.CreateUser,
    Permission.ReadContent,
    Permission.UpdateContent,
    Permission.DeleteContent,
    Permission.PublishContent,
    Permission.ViewLogs,
  ];

  permissionsToTest.forEach((permission) => {
    const hasPermission = PermissionSystem.hasPermission(user, permission);
    console.log(`  ${permission}: ${hasPermission ? "✓" : "✗"}`);
  });
});

// Test content access
console.log("\n=== Content Access Testing ===");

content.forEach((article) => {
  console.log(`\n--- ${article.title} (${article.status}) ---`);
  users.forEach((user) => {
    const canAccess = PermissionSystem.canAccessContent(user, article);
    console.log(`  ${user.name}: ${canAccess ? "✓" : "✗"}`);
  });
});

// Test action permissions
console.log("\n=== Action Permission Testing ===");

const testActions = [
  { action: Permission.UpdateContent, content: content[1] }, // Draft article
  { action: Permission.PublishContent, content: content[1] }, // Draft article
  { action: Permission.DeleteContent, content: content[0] }, // Published article
];

testActions.forEach(({ action, content: testContent }) => {
  console.log(`\n--- ${action} on "${testContent.title}" ---`);
  users.forEach((user) => {
    const canPerform = PermissionSystem.canPerformAction(
      user,
      action,
      testContent
    );
    console.log(`  ${user.name}: ${canPerform ? "✓" : "✗"}`);
  });
});

// Demonstrate enum benefits
console.log("\n=== Enum Benefits Demo ===");

// Type safety demonstration
function createUser(
  name: string,
  email: string,
  role: UserRole,
  status: UserStatus
): User {
  return {
    id: Math.floor(Math.random() * 1000),
    name,
    email,
    role,
    status,
    createdAt: new Date(),
  };
}

// These work correctly
const newUser1 = createUser(
  "John",
  "john@example.com",
  UserRole.Editor,
  UserStatus.Active
);
const newUser2 = createUser(
  "Jane",
  "jane@example.com",
  UserRole.Moderator,
  UserStatus.Pending
);

console.log("Created users with enum types:");
console.log(
  `User 1: ${newUser1.name} - ${PermissionSystem.getRoleDisplayName(
    newUser1.role
  )}`
);
console.log(
  `User 2: ${newUser2.name} - ${PermissionSystem.getRoleDisplayName(
    newUser2.role
  )}`
);

// These would cause TypeScript errors (uncomment to see):
// const invalidUser = createUser("Invalid", "invalid@example.com", "invalid_role", "invalid_status");
// const wrongRole = createUser("Wrong", "wrong@example.com", UserRole.Admin, "invalid_status");

// Literal type demonstration
type Theme = "light" | "dark" | "auto";
type Size = "small" | "medium" | "large";

function createButton(text: string, theme: Theme, size: Size): string {
  return `Button: ${text} (${theme} theme, ${size} size)`;
}

console.log("\nLiteral type examples:");
console.log(createButton("Click me", "dark", "medium"));
console.log(createButton("Submit", "light", "large"));

// These would cause TypeScript errors (uncomment to see):
// console.log(createButton("Invalid", "purple", "huge"));

// Const assertion demonstration
const appConfig = {
  name: "MyApp",
  version: "1.0.0",
  features: ["auth", "dashboard", "reports"] as const,
  theme: "dark" as const,
} as const;

type AppConfig = typeof appConfig;
type Feature = (typeof appConfig.features)[number]; // "auth" | "dashboard" | "reports"

console.log("\nConst assertion example:");
console.log("App config:", appConfig);
console.log("Features type:", "auth" | "dashboard" | "reports");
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
=== User Roles and Access Levels Demo ===

=== Permission Testing ===

--- Alice SuperAdmin (Super Administrator) ---
Status: Active
Access Level: 5
  create_user: ✓
  read_content: ✓
  update_content: ✓
  delete_content: ✓
  publish_content: ✓
  view_logs: ✓

--- Bob Admin (Administrator) ---
Status: Active
Access Level: 4
  create_user: ✓
  read_content: ✓
  update_content: ✓
  delete_content: ✓
  publish_content: ✓
  view_logs: ✓

--- Charlie Author (Author) ---
Status: Active
Access Level: 2
  create_user: ✗
  read_content: ✓
  update_content: ✓
  delete_content: ✗
  publish_content: ✗
  view_logs: ✗

--- Diana User (User) ---
Status: Active
Access Level: 1
  create_user: ✗
  read_content: ✓
  update_content: ✗
  delete_content: ✗
  publish_content: ✗
  view_logs: ✗

--- Eve Suspended (Moderator) ---
Status: Suspended
Access Level: 3
  create_user: ✗
  read_content: ✗
  update_content: ✗
  delete_content: ✗
  publish_content: ✗
  view_logs: ✗

=== Content Access Testing ===

--- Published Article (published) ---
  Alice SuperAdmin: ✓
  Bob Admin: ✓
  Charlie Author: ✓
  Diana User: ✓
  Eve Suspended: ✗

--- Draft Article (draft) ---
  Alice SuperAdmin: ✓
  Bob Admin: ✓
  Charlie Author: ✓
  Diana User: ✗
  Eve Suspended: ✗

--- Review Article (review) ---
  Alice SuperAdmin: ✓
  Bob Admin: ✓
  Charlie Author: ✗
  Diana User: ✗
  Eve Suspended: ✗

=== Action Permission Testing ===

--- update_content on "Draft Article" ---
  Alice SuperAdmin: ✓
  Bob Admin: ✓
  Charlie Author: ✓
  Diana User: ✗
  Eve Suspended: ✗

--- publish_content on "Draft Article" ---
  Alice SuperAdmin: ✓
  Bob Admin: ✓
  Charlie Author: ✗
  Diana User: ✗
  Eve Suspended: ✗

--- delete_content on "Published Article" ---
  Alice SuperAdmin: ✓
  Bob Admin: ✓
  Charlie Author: ✗
  Diana User: ✗
  Eve Suspended: ✗

=== Enum Benefits Demo ===
Created users with enum types:
User 1: John - Editor
User 2: Jane - Moderator

Literal type examples:
Button: Click me (dark theme, medium size)
Button: Submit (light theme, large size)

Const assertion example:
App config: { name: 'MyApp', version: '1.0.0', features: [ 'auth', 'dashboard', 'reports' ], theme: 'dark' }
Features type: auth | dashboard | reports
```

### Step 7: Bonus Challenges

1. Add more user roles and permissions
2. Create a role hierarchy system
3. Add time-based permissions (expiring access)
4. Create a permission inheritance system
5. Add audit logging for permission checks
6. Create a role management interface

## 🧠 Reflection

How does TS enforce enum constraints?

**Think about:**

- What are the benefits of using enums over plain strings or numbers?
- How do enums help prevent typos and invalid values?
- When would you choose enums over literal types?
- How do enums improve code readability and maintainability?

**Write your answer here:**

```
[Your reflection goes here - just a few sentences about what you learned]
```

## 📖 Additional Reading

- [TypeScript Enums](https://www.typescriptlang.org/docs/handbook/enums.html)
- [TypeScript Literal Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#literal-types)
- [TypeScript Const Assertions](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-3-4.html#const-assertions)

## ✅ Success Criteria

- [ ] I understand what enums are and how to create them
- [ ] I can use enums for constant values
- [ ] I understand what literal types are and when to use them
- [ ] I can combine enums and literal types effectively
- [ ] I can create type-safe constants and configurations
- [ ] I understand the benefits of enums over plain strings
- [ ] I successfully created a user roles and access system
- [ ] I can debug enum and literal type issues
- [ ] I understand when to use enums vs literal types

## 🎉 Congratulations!

You've learned how to use enums and literal types to create type-safe constants and configurations! These features make your code more reliable and prevent common errors. Tomorrow we'll learn about working with the DOM in TypeScript - how to safely interact with HTML elements using TypeScript's type system!
